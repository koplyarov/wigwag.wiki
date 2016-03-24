[[Back to home|Home]]

# Table of contents
* [The slides](#the-slides)
* [Disclaimer](#disclaimer)
* [Common signals problems](#common-signals-problems)
  * [No way to obtain an associated state](#no-way-to-obtain-an-associated-state)
  * [Nonblocking disconnect method](#nonblocking-disconnect-method)
  * [No safe way to disconnect an asynchronous handler](#no-safe-way-to-disconnect-an-asynchronous-handler)
* [Wigwag approach](#wigwag-approach)
  * [Populators](#populators)
  * [Blocking disconnect method](#blocking-disconnect-method)
  * [Safely disconnecting async handlers](#safely-disconnecting-async-handlers)
* [Code comparison](#code-comparison)

# The slides
[Here](https://docs.google.com/presentation/d/1onjdLqQImiW_dqwZOVU2qkKlVLXy97M8ku09ncP7pWM/edit?usp=sharing) you can find some slides if you prefer that way of reading. They don't cover the topic as good as this page, but express the main ideas quite well.

# Disclaimer
* The code at this page focuses the specific issues, thus has a poor design
* The classes here do not contain anything that is not related to the signals
* I widely use a type alias _TypePtr_, which is actually an <i>std::shared_ptr&lt;Type&gt;</i>

# Common signals problems
Most signal implementations (e.g. boost::signals2 and Qt) have the following design problems:
* No way to obtain an associated state
* A nonblocking disconnect method
* No safe way to disconnect an asynchronous handler

Now, let's consider these problems in detail.

## No way to obtain an associated state
There is no natural way to connect to a signal and obtain the object’s state without a race condition

### The problem
Let’s implement a *StorageManager* class that manages removable storages (USB sticks, DVD disks, etc.)
```c++
class StorageManager
{
public:
	std::vector<StoragePtr> GetStorages() const;
	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;

	// ...
};
```

If you try to connect to the signal and obtain the storages that have been added before you connected, you will soon discover a race condition in your code.

It doesn't work this way...
```c++
storageManager->OnStorageAdded.connect(&StorageHandler);

// If a storage device is added before the for loop, we get it twice
for (auto&& storage : storageManager->GetStorages())
	StorageHandler(storage);
```

...and it doesn't work that way
```c++
for (auto&& storage : storageManager->GetStorages())
	StorageHandler(storage);

// If a storage device is added before we connect to a signal, it is lost
storageManager->OnStorageAdded.connect(&StorageHandler);
```

### Common solution
Well since there is a race condition, it looks natural to guard the state with a mutex. So you add a getter for one.
```c++
class StorageManager
{
public:
	std::recursive_mutex& GetMutex() const;

	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;
	std::vector<StoragePtr> GetStorages() const;

	// ...
};

// ...

{
	std::lock_guard<std::recursive_mutex> l(storageManager->GetMutex());

	storageManager->OnStorageAdded.connect(&StorageHandler);
	for (auto&& storage : storageManager->GetStorages())
		StorageHandler(storage);
}
```

This code actually works, but has some issues:
* If you want to use a nonrecursive mutex, you cannot lock it inside the *GetStorages* method anymore, so you actually lose the thread-safety of the *StorageManager*
* You cannot eliminate the copying of the storages collection in the *GetStorages* method without losing the thread-safety of the *StorageManager*
* You are forced to expose the *std::vector* (or any other container) in the *StorageManager* public interface, although it's just some implementation details
* The code that connects to a signal is large, and looks very copy-pasted for any signal with an associated state

## Nonblocking disconnect method
The *disconnect* method does not guarantee that the execution flow is out of the signal handler right after disconnecting.

### The problem
Let’s implement a simple _MediaScanner_ class
```c++
class MediaScanner
{
private:
	boost::signals2::connection	_connection;

public:
	MediaScanner(const StorageManagerPtr& storageManager)
	{ _connection = storageManager->OnStorageAdded.connect([&](const StoragePtr& s) { this->StorageHandler(s); }); }

	~MediaScanner()
	{
		_connection.disconnect();
		// The handler still may be executed in the storage manager’s thread
		// This will lead to accessing the destroyed MediaScanner object
	}

private:
	void StorageHandler(const StoragePtr& storage)
	{ /* Long process here */ }
};
```
The naive implementation doesn't work because the *disconnect* method only guarantees that if the signal is invoked after disconnecting, it will not invoke the disconnected handler.  
But if the handler is being executed in another thread, the disconnect method does not wait for its completion, so you destroy the *MediaScanner* object while still accessing it from the handler. This, of course, leads to a crash.

### Common solution
**Qt:**  
In Qt every object belongs to a certain thread, and its slots (handlers) are invoked in that thread only. If you want to safely disconnect from a signal when deleting and object, you should invoke the *deleteLater* method that guarantees that the real deletion will be performed in the object's thread and that no object's slots will be invoked after the deletion.
```c++
mediaScanner->deleteLater();
```
The _mediaScanner_ object will be deleted from the object's thread stritly after all its handlers finished working. This is good solution, which however relies heavily on the Qt object-thread model, so you cannot use it with your own threads (or _std::thread_).

**boost:**  
Boost suggests using the *slot_type::track_foreign* method (*slot_type::track* if you use *boost::weak_ptr*). You should pass a *weak_ptr* to some object as a parameter, and the signal handler will be disconnected after the *weak_ptr* expires.

Now you need a *weak_ptr* to a connected object. The most reasonable way to achieve that is to implement a factory method that creates a *MediaScanner* object, properly connects it to a signal, and returns a *shared_ptr* to it.

```c++
class MediaScanner
{
public:
	static std::shared_ptr<MediaScanner> Create(const StorageManagerPtr& storageManager)
	{
		std::lock_guard<std::recursive_mutex> l(storageManager->GetMutex());

		MediaScannerPtr result(new MediaScanner);

		boost::signals2::signal<void(const StoragePtr&)>::slot_type
			slot(bind(&MediaScanner::StorageHandler, result.get(), _1));
		slot.track_foreign(result);

		storageManager->OnStorageAdded.connect(slot);
		for (auto&& storage : storageManager->GetStorages())
			result->StorageHandler(storage);

		return result;
	}

private:
	MediaScanner() // private constructor!
	{ /* initialize everything except signal connections * / }

	void StorageHandler(const StoragePtr& storage);
	{ /* Long process here */ }
};
```

Whoa, all this code for nothing but connecting to a single signal?

Again, this code works, but has some drawbacks:
* Damn lot of code that you will copy-paste for each and every signal
* The initialization of a *MediaScanner* object is split into two parts: signals-related and everything else
* You are forced to use own the *MediaScanner* object via *shared_ptr*
* You cannot be sure that a *MediaScanner* object is destroyed after you release the last *shared_ptr* referencing it. This may be an issue if the *MediaScanner* uses some limited resource, which you want to reuse after destroying the *MediaScanner*.

## No safe way to disconnect an asynchronous handler
The *disconnect* method does not cancel the already-fired async handlers.

### The problem
Now it is time to implement a model for some imaginary MVC framework. It should handle all found media files, and append a row for each one.

The important thing here is that the model is a UI object, so it should be accessed from the UI thread only. So you have to pass the media file to the UI thread in the signal handler.

Also, you usually have no way to use a *shared_ptr* for holding an instance of your model because the UI system has its own parent-child hierarchy. This raises the previous problem but that is not the main point, so I will not dwell on that here.

```c++
class MediaUiModel : public UiModel<MediaUiModelRow>
{
private:
	boost::io_service&             _uiThread;
	boost::signals2::connection    _connection;

public:
	MediaUiModel(boost::io_service& uiThread, const MediaScanner& scanner)
		: _uiThread(uiThread)
	{
		std::lock_guard<std::recursive_mutex> l(scanner.GetMutex());
		scanner.OnMediaFound.connect([&](const MediaPtr& m) { this->MediaHandler(m); });
		for (auto&& m : scanner.GetMedia())
			AppendRow(MediaUiModelRow(m))
	}

	~MediaUiModel()
	{
		_connection.disconnect();
	}

private:
	void MediaHandler(const MediaPtr& m) // This method is not invoked from the UI thread
	{
		_uiThread.post([&]() { this->AppendRow(MediaUiModelRow(m)); });
	}
};
```
The *MediaHandler* method is invoked from the *MediaScanner* thread, and posts the message to the UI thread.
Unfortunately, when you disconnect a signal handler and destroy the *MediaUiModel* object, there might be some pending messages in the UI thread, that will later access the destroyed *MediaUiModel*.

### Common solution
**Qt:**  
In Qt you use same the *deleteLater* method:
```c++
model->deleteLater();
```

**boost:**  
If you are lucky, and your UI framework has some *deleteLater* analogue, you just make a public method that disconnect the model, and then calls *deleteLater*. Everything works the same way as in Qt, except you still have to fix the previous problem. You will probably use a *shared_ptr* to *impl* class, that you will connect to the signals with a tracking slot, but that's not really a rocket science.

If you are not that lucky, and your UI framework requires deleting model at a certain moment of time, things get much worse. I don't really want to duplicate that much code, so you can read a working solution [here](#boost-async-handler).

# Wigwag approach
The wigwag library is designed with respect to these problems. The resulting code is much clearer, and the signals have quite good [[performance and memory footprint|Benchmarks]] due to a simpler design.

## Populators
A populator is a function that is passed to a signal constructor, and is invoked when a new handler is connected to a signal. The handler is passed as a parameter, and signal owner may implement any state populating algorithm.
```c++
StorageManager::StorageManager()
	: OnStorageAdded([&](const std::function<void(const StoragePtr&)>& h) { for (auto&& s : _storages) h(s); })
{ }
```

Or you may use the *decltype* operator:
```c++
StorageManager::StorageManager()
	: OnStorageAdded([&](const decltype(OnStorageAdded)::handler_type& h) { for (auto&& s : _storages) h(s); })
{ }
```

Or if you use C++14, the signal initialization may be as short as this:
```c++
StorageManager::StorageManager()
	: OnStorageAdded([&](auto&& h) { for (auto&& s : _storages) h(s); })
{ }
```

So, the client code just invokes the [[signal::connect|signal#connect]] method to atomically receive the already-there storages and subscribe to the new ones.
```c++
wigwag::token t = storageManager->OnStorageAdded.connect(&StorageHandler);
```

## Blocking disconnect method
Unlike the boost::signals2 and Qt implementations, wigwag signals have a blocking disconnect method (actually, [[token::reset|token#reset]] or [[token destructor|token#destructor]]). You may be absolutely sure that the handler is not being executed in any threads after you disconnected it, so you may safely destroy anything it has access to. Actually, this is a concept similar to the std::thread::join method.

```c++
class MediaScanner
{
private:
	wigwag::token	         _token;

public:
	MediaScanner(const StorageManagerPtr& storageManager)
	{ _token = storageManager->OnStorageAdded.connect([&](const StoragePtr& s) { this->StorageHandler(s); }); }

	~MediaScanner()
	{ _token.reset(); } // This line blocks if the signal handler is being executed from another thread

private:
	void StorageHandler(const StoragePtr& storage)
	{ /* Long process here */ }
};
```

## Safely disconnecting async handlers
Wigwag library supports asynchronous handlers, and disconnecting them is absolutely as safe as disconnecting the synchronous ones. You may still be sure that the handler is not being executed in its thread after you disconnected it.

If you need an asynchronous handler, you should use the [[signal::connect|signal#connect]] overload with a [[task_executor]] parameter. When a signal is fired, the handler is invoked in that *task_executor*.

```c++
class MediaUiModel : public UiModel<MediaUiModelRow>
{
private:
	wigwag::token    _token;

public:
	MediaUiModel(const std::shared_ptr<wigwag::task_executor>& uiThread, const MediaScanner& scanner)
	{ _token = scanner.OnMediaFound.connect(uiThread, [&](const MediaPtr& m) { this->AppendRow(MediaUiModelRow(m)); }); }

	~MediaUiModel()
	{ _token.reset(); }
};
```

You just call the same [[token::reset|token#reset]] method and then may destroy whatever the handler has been accessed.

# Code comparison
So, here's some code for you to compare.

There are three classes:
* A *StorageManager* class that notifies upper layers of new removable storages
* A *MediaScanner* class that handles the removable storages and scans them for media files
* A *MediaUiModel* class that is a UI model for presenting the found media files

## wigwag
**StorageManager.hpp**
```c++
class StorageManager
{
private:
	std::vector<StoragePtr>    _storages;

public:
	StorageManager()
		: OnStorageAdded([&](const std::function<void(const StoragePtr&)>& h) { for (auto&& s : _storages) h(s); })
	{ /* ... */ }

	wigwag::signal<void(const StoragePtr&)> OnStorageAdded;

private:
	void AddStorage(const StoragePtr& storage)
	{
		std::lock_guard<std::recursive_mutex> l(_storages.lock_primitive());
		_storages.push_back(storage);
		OnStorageAdded(storage);
	}
};
```

**MediaScanner.hpp**
```c++
class MediaScanner
{
private:
	std::vector<MediaPtr>    _media;
	wigwag::token	         _token;

public:
	MediaScanner(const StorageManagerPtr& storageManager)
		: OnMediaFound([&](const std::function<void(const MediaPtr&)>& h) { for (auto&& m : _media) h(m); })
	{ _token = storageManager->OnStorageAdded.connect([&](const StoragePtr& s) { this->StorageHandler(s); }); }

	~MediaScanner()
	{ _token.reset(); }

	wigwag::signal<void(const MediaPtr&)> OnMediaFound;

private:
	void StorageHandler(const StoragePtr& storage)
	{ /* Long process here */ }
};
```

**MediaUiModel.hpp**
```c++
class MediaUiModel : public UiModel<MediaUiModelRow>
{
private:
	wigwag::token    _token;

public:
	MediaUiModel(const std::shared_ptr<wigwag::task_executor>& uiThread, const MediaScanner& scanner)
	{ _token = scanner.OnMediaFound.connect(uiThread, [&](const MediaPtr& m) { this->AppendRow(MediaUiModelRow(m)); }); }

	~MediaUiModel()
	{ _token.reset(); }
};
```

## boost::signals2
**StorageManager.hpp**
```c++
class StorageManager
{
private:
	std::vector<StoragePtr>            _storages;
	mutable std::recursive_mutex       _mutex;

public:
	StorageManager()
	{ /* ... */ }

	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;

	std::recursive_mutex& GetMutex() const
	{ return _mutex; }

	std::vector<StoragePtr> GetStorages() const
	{
		std::lock_guard<std::recursive_mutex> l(_mutex);
		return _storages;
	}

private:
	void AddStorage(const StoragePtr& storage)
	{
		std::lock_guard<std::recursive_mutex> l(_mutex);
		_storages.push_back(storage);
		OnStorageAdded(storage);
	}
};
```

**MediaScanner.hpp**
```c++
class MediaScanner
{
private:
	std::vector<MediaPtr>            _media;
	mutable std::recursive_mutex     _mutex;

public:
	static shared_ptr<MediaScanner> Create(const StorageManagerPtr& storageManager)
	{
		std::lock_guard<std::recursive_mutex> l(storageManager->GetMutex());

		MediaScannerPtr result(new MediaScanner);

		boost::signals2::signal<void(const StoragePtr&)>::slot_type slot(std::bind(&MediaScanner::StorageHandler, result.get(), std::placeholders::_1));
		slot.track_foreign(result);

		storageManager->OnStorageAdded.connect(slot);
		for (auto&& storage : storageManager->GetStorages())
			result->StorageHandler(storage);

		return result;
	}

	boost::signals2::signal<void(const MediaPtr&)> OnMediaFound;

	std::recursive_mutex& GetMutex() const
	{ return _mutex; }

	std::vector<MediaPtr> GetMedia() const
	{
		std::lock_guard<std::recursive_mutex> l(_mutex);
		return _media;
	}

private:
	MediaScanner()
	{ }

	void StorageHandler(const StoragePtr& storage);
	{ /* Long process here */ }
};
```

<a name="boost-async-handler"/>
**MediaUiModel.hpp**
```c++
// You would probably move this helper to a separate header file, but the remaining code is still crazy
template < typename Signature_ >
class AsyncToUiHandlerWrapper
{
private:
	boost::io_service&          _uiThread;
	std::function<Signature_>   _realHandler;
	bool                        _released;
	mutable std::mutex          _mutex;

public:
	AsyncToUiHandlerWrapper(boost::io_service& uiThread, std::function<Signature_> realHandler)
		: _uiThread(uiThread), _realHandler(realHandler), _released(false)
	{ }

	void Release()
	{
		std::lock_guard<std::mutex> l(_mutex);
		_released = true;
	}

	template < typename... Args_ >
	static void AsyncHandler(const std::weak_ptr<AsyncToUiHandlerWrapper>& selfWeak, Args_&&... args)
	{
		auto self = selfWeak.lock();

		std::lock_guard<std::mutex> l(self->_mutex);
		if (!self->_released) // The AsyncToUiHandlerWrapper hasn't been released, thus _uiThread still references an alive object
			self->_uiThread.post(std::bind(&AsyncToUiHandlerWrapper::UiThreadHandler<Args_&...>, selfWeak, std::forward<Args_>(args)...)));
	}

private:
	template < typename... Args_ >
	static void UiThreadHandler(const std::weak_ptr<AsyncToUiHandlerWrapper>& selfWeak, Args_&&... args)
	{
		auto self = selfWeak.lock();
		if (!self)
			return;

		if (!self->_released) // The AsyncToUiHandlerWrapper hasn't been released, thus _realHandler still references alive UI objects
			self->_realHandler(std::forward<Args_>(args)...);
	}
};


class MediaUiModel : public UiModel<MediaUiModelRow>
{
private:
	using AsyncMediaHandler = AsyncToUiHandlerWrapper<void(const MediaPtr&)>;

private:
	std::shared_ptr<AsyncMediaHandler>    _asyncHandler;

public:
	MediaUiModel(boost::io_service& uiThread, const MediaScanner& scanner)
	{
		try
		{
			_asyncHandler = std::make_shared<AsyncMediaHandler>(std::ref(uiThread), [&](const MediaPtr& m) { this->AppendRow(MediaUiModelRow(m)); });

			std::lock_guard<std::recursive_mutex> l(scanner.GetMutex());

			boost::signals2::signal<void(const MediaPtr&)>::slot_type
				slot(std::bind(&AsyncMediaHandler::AsyncHandler<const MediaPtr&>, std::weak_ptr<AsyncMediaHandler>(_asyncHandler), std::placeholders::_1));
			slot.track_foreign(_asyncHandler);
			scanner.OnMediaFound.connect(slot);

			for (auto&& m : scanner.GetMedia())
				AppendRow(MediaUiModelRow(m));
		}
		catch (...)
		{
			Destroy();
			throw;
		}
	}

	~MediaUiModel()
	{ Destroy(); }

private:
	void Destroy()
	{
		if (_asyncHandler)
			_asyncHandler->Release(); // Async code does not access MediaUiModel after this line, so it is safe to destroy other members
		_asyncHandler.reset();
	}
};
```