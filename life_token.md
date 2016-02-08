[[Back to reference|Reference]]

```c++
class life_token
{
public:
	class checker
	{
	public:
		checker(const life_token& token);
	};

	class execution_guard
	{
	public:
		execution_guard(const life_token::checker& checker);
		~execution_guard();

		bool is_alive() const;
	};

public:
	life_token();
	life_token(life_token&& other);
	~life_token();

	life_token(const life_token&) = delete;
	life_token& operator = (const life_token&) = delete;
};
```

A class for ...  
You can also use it in your code for ...

# Table of contents
* [Nested types](#nested-types)
  * [checker](#checker)
  * [execution_guard](#execution_guard)
* [Constructors and destructors](#constructors-and-destructors)
  * [default constructor](#default-constructor)
  * [move constructor](#move-constructor)
  * [destructor](#destructor)
  * [copy constructor](#copy-constructor)
* [Operators](#operators)
  * [operator =](#assignment-operator)

# Nested types
## checker
```c++
class life_token::checker
{
public:
	checker(const life_token& token);
};
```
Blah...

## execution_guard
```c++
class life_token::execution_guard
{
public:
	execution_guard(const life_token::checker& checker);
	~execution_guard();

	bool is_alive() const;
};
```
Blah...


# Constructors and destructors
## default constructor
```c++
life_token();
```
Creates a life_token object.

## move constructor
```c++
life_token(life_token&& other);
```
Moves a life_token object.

## destructor
```c++
~life_token()
```
Destroys a life_token object

## copy constructor
```c++
life_token(const life_token&) = delete;
```
The copy constructor is prohibited

# Operators
## operator =
```c++
life_token& operator = (const life_token&) = delete;
```
The assignment operator is prohibited