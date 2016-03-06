[[Back to home|Home]]

# Table of contents
* [Two common problems](#two-common-problems)
  * [Obtaining an associated state](#obtaining-an-associated-state)
  * [Nonblocking disconnect method](#nonblocking-disconnect-method)
* [Wigwag approach](#wigwag-approach)
  * [Populators](#populators)
  * [Blocking disconnect method](#blocking-disconnect-method)
* [Code comparison](#code-comparison)

# Two common problems
Most signal implementations have two common problems:
* Obtaining an associated state
* A nonblocking disconnect method

## Obtaining an associated state
There is no natural way to connect to a signal and get the object’s state without a race condition

### The Problem
Let’s implement a StorageManager class that manages removable storages (USB sticks, DVD disks, etc.)
```c++
struct StorageManager
{
	std::vector<StoragePtr> GetStorages() const;
	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;
};
```

There’s a race condition in the client code.  
It doesn't work this way...
```c++
storageManager->OnStorageAdded.connect(&StorageHandler);

// If a storage device is added before the for loop, we get it twice
for (const auto& storage : storageManager->GetStorages())
	StorageHandler(storage);
```

...and it doesn't work that way
```c++
for (const auto& storage : storageManager->GetStorages())
	StorageHandler(storage);

// If a storage device is added before we connect to a signal, it is lost
storageManager->OnStorageAdded.connect(&StorageHandler);
```

### Common solution
```c++
struct StorageManager
{
	std::mutex& GetMutex() const;

	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;
	std::vector<StoragePtr> GetStorages() const;
};

// ...

{
	std::lock_guard<std::mutex> l(storageManager->GetMutex());

	storageManager->OnStorageAdded.connect(&StorageHandler);
	for (const auto& storage : storageManager->GetStorages())
		StorageHandler(storage);
}
```

## Nonblocking disconnect method
The “disconnect” method does not guarantee that the execution flow is out of the signal handler right after disconnecting.

### The Problem
Let’s implement a simple MediaScanner class
```c++
class MediaScanner
{
private:
	boost::signals2::connection	_connection;

public:
	MediaScanner(const StorageManagerPtr& storageManager)
	{
		_connection = storageManager->OnStorageAdded.connect(
		bind(&MediaScanner::StorageHandler, this, _1));
	}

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
Blah blah

### Common solution
```c++
class MediaScanner
{
public:
	static shared_ptr<MediaScanner> Create(const StorageManagerPtr& storageManager)
	{
		lock_guard<mutex> l(storageManager->GetMutex());

		MediaScannerPtr result(new MediaScanner);

		signal<void(const StoragePtr&)>::slot_type
		slot(bind(&MediaScanner::StorageHandler, result.get(), _1));
		slot.track(result);

		storageManager->OnStorageAdded.connect(slot);
		for (const auto& storage : storageManager->GetStorages())
			result->StorageHandler(storage);

		return result;
	}

private:
	MediaScanner() // private constructor!
	{ }

	void StorageHandler(const StoragePtr& storage);
	{ /* Long process here */ }
};
```

# Wigwag approach
## Populators
## Blocking disconnect method

# Code comparison
## wigwag
**StorageManager.hpp**
```c++
class StorageManager
{
private:
	std::vector<StoragePtr>    _storages;

public:
	StorageManager()
		: OnStorageAdded([&](const std::function<void(const StoragePtr&)>& h) { for (s : _storages) h(s); })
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
	wigwag::token	_token;

public:
	MediaScanner(const StorageManagerPtr& storageManager)
	{ _token = storageManager->OnStorageAdded.connect(bind(&MediaScanner::StorageHandler, this, _1)); }

	~MediaScanner()
	{ _token.reset(); }

private:
	void StorageHandler(const StoragePtr& storage)
	{ /* Long process here */ }
};
```

## boost::signals2
**StorageManager.hpp**
```c++
class StorageManager
{
private:
	std::vector<StoragePtr>           _storages;
	mutable std::recursive_mutex       _mutex;

public:
	StorageManager()
	{ /* ... */ }

	boost::signals2::signal<void(const StoragePtr&)> OnStorageAdded;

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
public:
	static shared_ptr<MediaScanner> Create(const StorageManagerPtr& storageManager)
	{
		lock_guard<mutex> l(storageManager->GetMutex());

		MediaScannerPtr result(new MediaScanner);

		signal<void(const StoragePtr&)>::slot_type
		slot(bind(&MediaScanner::StorageHandler, result.get(), _1));
		slot.track(result);

		storageManager->OnStorageAdded.connect(slot);
		for (const auto& storage : storageManager->GetStorages())
			result->StorageHandler(storage);

		return result;
	}

private:
	MediaScanner()
	{ }

	void StorageHandler(const StoragePtr& storage);
	{ /* Long process here */ }
};
```
