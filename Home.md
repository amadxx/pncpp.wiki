# pncpp
Python native C++ library wrapper and name mangle tool

# Overview 

pncpp allows to easily wrap C++ classes in shared libraries loaded by ctypes on Linux and Windows.

It calls methods directrly using ctypes, so nothing should be modified in library.

GCC style name mangling is used to generate function name signature, so only libraries compiled by gcc are supported.

## How to use

1. Create .cpp file with your code
2. Compile it to shared library: `g++ file.cpp -shared -fpic -o mylib.so`
3. Decorate python methots by `@cxx_method`
4. To create class mirror in python inherit from `CXXStruct` and decorate by `@cxx_struct`
5. Load library via ctypes: `mylib = ctypes.CDLL("mylib.so")`
6. Link non-class methods directly: `some_func.link_with(mylib)`
7. Link class methods: `SomeClass.link_with(mylib)`

### Simple function example
Create .cpp file with your code:
    
    int sum(int a, int b)
    {
        return a + b;
    }

Compile it to shared library:
    
    g++ file.cpp -shared -fpic -o mylib.so

Decorate python method via `@cxx_method`:
    
    from pncpp import *
    
    @cxx_method(t_int, t_int, t_int, name="sum")
    sum(a, b):
        pass

Link load library and link method to it:
    
     import ctypes

     mylib = ctypes.CDLL("mylib.so")
     sum.link_with(mylib)

Use it:
    
    print sum(2, 5)  # will print 7

  
### Simple C++ class example

C++ code:
    
    #include <iostream>
    
    using namespace std;
    
    class HelloWorld
    {
        public:
            const char* text;
            HelloWorld(const char* text);
            void print_text(int some_int);
            ~HelloWorld();
    };
    
    HelloWorld::HelloWorld(const char* text):text(text)
    {
        cout<<"HelloWorld::HelloWorld("<<this<<")"<<endl;
    }
    
    void HelloWorld::print_text(int some_int)
    {
        cout<<"print_text: "<<text<<endl;
        cout<<"some_int: "<<some_int<<endl;
    }
    
    HelloWorld::~HelloWorld()
    {
        cout<<"HelloWorld::~HelloWorld("<<this<<")"<<endl;
    }

Python wrapper:

    from pncpp import *
    import ctypes
    
    @cxx_struct(virtual=0)
    class HelloWorld(CXXStruct):
    
        _fields_ = [("text", ctypes.c_char_p)]
    
        def __init__(self, text):
            super(HelloWorld, self).__init__()
            self.construct(text)
    
        @cxx_constructor(t_char.const().ptr())
        def construct(self, text):
            pass
    
        @cxx_method(t_void, t_int)
        def print_text(self, some_int):
            pass
    
        @cxx_destructor()
        def destroy(self):
            pass

Usage:

    if __name__ == '__main__':

        hw_lib = ctypes.CDLL("hw.dll")  # or 'hw.so'
    
        HelloWorld.link_with(hw_lib)
    
        x = HelloWorld("Hello, world!")
        x.print_text(42)
        x.text = "Other text from python"
        x.print_text(777)
    
        x.destroy()

Output:

    HelloWorld::HelloWorld(0x24f0090)
    print_text: Hello, world!
    some_int: 42
    print_text: Other text from python
    some_int: 777
    HelloWorld::~HelloWorld(0x24f0090)

## Types
<table>
<tr><th>Type</th><th>gxxtypes representation</th><th>ctypes representation</th><th>Notes</th></tr>
<tr><td>void</td><td>t_void</td><td>None</td><td></td></tr>
<tr><td>void*</td><td>t_void.ptr()</td><td>c_void_p</td><td></td></tr>
<tr><td>char</td><td>t_char</td><td>c_char</td><td></td></tr>
<tr><td>char*</td><td>t_char.ptr()</td><td>POINTER(c_char)</td><td></td></tr>
<tr><td>char*</td><td>t_char_p</td><td>c_char_p</td><td>Use for strings</td></tr>
<tr><td>char&</td><td>t_char.ref()</td><td>POINTER(c_char)</td><td></td></tr>
<tr><td>const char*</td><td>t_char.const().ptr()</td><td>POINTER(c_char)</td><td></td></tr>
<tr><td>const char*</td><td>t_char_p.const()</td><td>c_char_p</td><td>Use for strings</td></tr>
<tr><td>const char&</td><td>t_char.const().ref()</td><td>POINTER(c_char)</td><td></td></tr>
<tr><td>signed char</td><td>t_signed_char</td><td>c_char</td><td></td></tr>
<tr><td>unsigned char</td><td>t_unsigned_char</td><td>c_char</td><td></td></tr>
<tr><td>short</td><td>t_short</td><td>c_short</td><td></td></tr>
<tr><td>unsigned short</td><td>t_unsigned_short</td><td>c_ushort</td><td></td></tr>
<tr><td>int</td><td>t_int</td><td>c_int</td><td></td></tr>
<tr><td>unsigned int</td><td>t_unsigned_int</td><td>c_uint</td><td></td></tr>

<tr><td>long</td><td>t_long</td><td>c_long</td><td></td></tr>
<tr><td>unsigned long</td><td>t_unsigned_long</td><td>c_ulong</td><td></td></tr>

<tr><td>long long</td><td>t_long_long</td><td>c_longlong</td><td></td></tr>
<tr><td>unsigned long long</td><td>t_unsigned_long_long</td><td>c_ulonglong</td><td></td></tr>
<tr><td>UserClass</td><td>UserClass</td><td>Structure</td><td></td></tr>
<tr><td>UserClass*</td><td>UserClass.ptr()</td><td>POINTER(Structure)</td><td></td></tr>
<tr><td>UserClass&</td><td>UserClass.ref()</td><td>POINTER(Structure)</td><td></td></tr>
<tr><td>const UserClass*</td><td>UserClass.const().ptr()</td><td>POINTER(Structure)</td><td></td></tr>
<tr><td>const UserClass&</td><td>UserClass.const().ref()</td><td>POINTER(Structure)</td><td></td></tr>

</table>
