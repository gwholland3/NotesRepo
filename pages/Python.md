- Python3 documentation: [https://docs.python.org/3/](https://docs.python.org/3/)
- # Modules
	- A [module](https://docs.python.org/3/tutorial/modules.html) is just a standalone Python file. For example, the file `utils.py` would define an module called `utils`.
	- A module can be imported from another module, or you can execute a module directly, making it the main module of the process.
	- Within a module, its own name can be accessed with the global variable `__name__`.
		- The main module's name will always be `"__main__"`.
	- ## Importing
		- Ways to import a module:
			- `import utils`
			- `import utils as renamed_module`
			- `from utils import do_thing`
			- `from utils import do_thing as renamed_function`
			- `from utils import *`
				- Imports every name from the module except ones that start with `_`.
			- `import importlib; importlib.reload(utils)`
				- Allows you to import a module a second time, e.g. if the module contents have changed since the first import.
		- When you run `import my_module`, Python [searches](https://docs.python.org/3/tutorial/modules.html) for `my_module` as follows:
			- Check if `my_module` is a built-in module (like `sys`).
			- Check if `my_module.py` is located in any of the directories listed in `sys.path`.
		- `sys.path` is typically [constructed](https://docs.python.org/3/library/sys_path_init.html#sys-path-init) with:
			- The directory containing the main module, or the current directory if there is no main module (e.g. for interactive Python).
			- The `PYTHONPATH` environment variable.
			- An installation-dependent default directory, e.g. `/usr/lib/python3.11/`.
	- ## Packages
		- A [package](https://docs.python.org/3/tutorial/modules.html#packages) is a collection of modules.
			- More technically, it's a single directory of modules containing an `__init__.py` file.
			- The `__init__.py` file marks the directory as a *regular* package - a directory of modules without an `__init__.py` files is treated as a [*namespace*](https://docs.python.org/3/glossary.html#term-namespace-package) package.
		- In Python terminology, a package is [also a module](https://docs.python.org/3/glossary.html#term-namespace-package).
			- Both are represented internally by an object of type `module`.
		- A package can contain subpackages.
		- ### Importing
			- Ways to import from a package:
				- `import my_package.my_subpackage.my_module`
				- `from my_package.my_subpackage import my_module`
				- `from my_package.my_subpackage.my_module import my_function`
				- `from my_package import *`
					- Imports all the names in the `__all__` list defined in the package's `__init__.py`.
				- `from . import my_sibling_module`
				- `from .. import my_sibling_package`
				- `from ..my_sibling_package import my_sibling_package_module`
- # Compilation
	- Python can be compiled down to bytecode, I think. I need to look more into this...
		- See my "Checking Syntax" section below.
- # POD
	- What is the best way to write Python programs in a [POD](https://en.wikipedia.org/wiki/Passive_data_structure) style?
	- [Dataclasses](https://docs.python.org/3/library/dataclasses.html) are interesting, especially frozen ones.
		- `kw_only=True` is good to apply too.
	- [Slots](https://docs.python.org/3/c-api/slots.html) (see [Wiki](https://wiki.python.org/python/archive/UsingSlots.html)) are also interesting.
- # Generators
	- The minute you add a [`yield`](https://docs.python.org/3/reference/expressions.html#yieldexpr) statement to a function's body, calling that function returns a generator object, rather than executing the function body.
	- There are two main methods for interacting directly with generator objects:
		- `next()`: executes the generator until its next `yield` or `return` statement
		- `send()`: same as `next()`, but passes in an input value to the generator where its function body resumes
- # Context Managers
	- Main docs: https://book.pythontips.com/en/latest/context_managers.html
	- The main purpose of context managers is to make it simple to write logic like the following:
	  ```
	  <set something up>
	  	<do a thing while the above thing is set up>
	  <clean up the above thing>
	  ```
	- Are context managers good for managing child processes?
- # Concurrency
	- ## Multiprocessing
		- [multiprocessing](https://docs.python.org/3/library/multiprocessing.html) is one package that implements concurrency in Python, by allowing you to kick off multiple processes.
		- `multiprocessing` provides [three ways](https://docs.python.org/3/library/multiprocessing.html#multiprocessing-start-methods) to start a new process:
			- "spawn": start a fresh Python interpreter process, running whatever Python you specified
			- "fork": the current Python interpreter process is forked (i.e. with the [os.fork()](https://docs.python.org/3/library/os.html#os.fork) function)
			- "forkserver": the current Python interpreter spawns a server process and requests that the server process fork a new process
	- ## Futures
		- There are two types of futures in Python: the ones from the `asyncio` library and the ones from the `concurrent.futures` library.
		- The former are discussed [here](((6a1ca207-476f-442f-a48c-2da3d3418bab))) - this section discusses the latter.
- # IPython
	- ## Getting an IPython Shell
		- Add this to the line of code you want to get a shell at:
		  ```python
		  import IPython; IPython.embed()
		  ```
	- ## IPython Tips and Tricks
		- See which variables are available in the current scope/context with `%who` - example:
		  ```python
		  In [8]: %who
		  my_var_1     my_var_2
		  ```
		- Get a reference to all the outputs of previous IPython commands with `Out` - example:
		  ```python
		  In [2]: 1
		  Out[2]: 1
		  
		  In [3]: 2
		  Out[3]: 2
		  
		  In [4]: Out
		  Out[4]: {2: 1, 3: 2}
		  
		  In [5]: Out[3]
		  Out[5]: 2
		  ```
		- Get a list of all modules available to import:
		  ```python
		  help("modules")
		  ```
		- List all available modules containing a substring:
		  ```python
		  help("modules <substring>")
		  ```
- # Inspecting Objects
	- ## Object Type
		- To check the type of an object that you have a reference to, you can do the following:
		  ```python
		  type(my_object)
		  ```
		- The [type()](https://docs.python.org/3/library/functions.html#type) function will return a [type](https://docs.python.org/3/library/stdtypes.html#bltin-type-objects) object (see a list of values [here](https://docs.python.org/3/library/types.html#module-types)). For example:
		  ```python
		  In [17]: type("hello")
		  Out[17]: str
		  
		  In [18]: type(type("hello"))
		  Out[18]: type
		  
		  In [19]: type(type(type("hello")))
		  Out[19]: type
		  ```
	- ## Object Attributes
		- In the event that you don't have great documentation for what methods and attributes an object has, but you have a reference to it, you can do the following:
		  ```python
		  dir(my_object)
		  ```
		- The [dir()](https://docs.python.org/3/library/functions.html#dir) function will return a list of strings, where each string represents the name of an attribute belonging to that object.
		- Apparently the following options are supposed to work as well, although I've hit RuntimeErrors while using them:
		  ```python
		  vars(my_object)
		  
		  my_object.__dict__ import
		  
		  inspect; inspect.getmembers(my_object)
		  ```
		- If you want to see only object methods, you can filter down the attributes with [callable()](https://docs.python.org/3/library/functions.html#callable). You can also use that to find all non-method attributes:
		  ```python
		  # Get all "callable" (i.e. method) attributes of my_object
		  [attr for attr in dir(my_object) if callable(getattr(my_object, attr))]
		  
		  # Get all methods of my_object except special methods
		  [attr for attr in dir(my_object) if callable(getattr(my_object, attr)) and not attr.startswith("__")]
		  
		  # Get all non-method attributes of my_object
		  [attr for attr in dir(my_object) if not callable(getattr(my_object, attr))]
		  
		  # Get all non-method attributes of my_object except special attributes
		  [attr for attr in dir(my_object) if not callable(getattr(my_object, attr)) and not attr.startswith("__")]
		  
		  # Get all non-special attributes of my_object
		  [attr for attr in dir(my_object) if not attr.startswith("__")]
		  ```
		- There's a chance you run into an error like this, due to scoping weirdness in IPython shells:
		  ```
		  NameError: name 'my_object' is not defined
		  ```
		- If that occurs, you can do this to fix it, then try again:
		  ```python
		  # LATER Add my_object to the global scope
		  globals()["my_object"] = my_object
		  ```
- # Checking Syntax
	- Interesting things to look into:
	  ```sh
	  python3 -m py_compile my_file.py
	  ```
- # Linting
	- You can get the Black formatter to ignore things like this:
	  ```python
	  print("I do not want Black to format this single line.")  # fmt: skip
	  
	  # fmt: off
	  print("I do not want Black to format this line.")
	  print("Nor this line.")
	  # fmt: on
	  ```
- # Libraries
	- ## Tenacity
		- Docs: https://tenacity.readthedocs.io/en/latest/
		- Source: https://github.com/jd/tenacity
		- Common `@retry()` args:
			- `retry` - determines whether the function should be retried.
				- Example: `retry=retry_if_exception_type(IOError)`
			- `stop` - determines when to stop retrying.
				- Example: `stop=stop_after_attempt(7)`
			- `wait` - determines how long to wait in between retries.
				- Example: `wait=wait_fixed(2)`
		- For any default `@retry()` arguments on a function, you can call that function with custom values with `my_retryable_function.retry_with(**my_retry_override_kwargs)`.