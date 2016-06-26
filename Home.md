# gxxtypes
Simple wrapper (based on ctypes) for C++ shared librares compiled by GCC 

# Overview 

Gxxtypes allows to easily wrap C++ classes in shared libraries loaded by ctypes on Linux and Windows.

It calls methods directrly using ctypes, so anythyng should be modified in library.

GCC style name mangling is used to generate function name signature, so only libraries compiled by gcc are supported.

## Wrapping a C++ class example

See more examples at: https://github.com/amadxx/gxxtypes/tree/master/examples

# gxxtypes
Simple wrapper (based on ctypes) for C++ shared librares compiled by GCC.

See [wiki](https://github.com/amadxx/gxxtypes/wiki) for more information.

# Overview 

Gxxtypes allows to easily wrap C++ classes in shared libraries loaded by ctypes on Linux and Windows.

It calls methods directrly using ctypes, so anythyng should be modified in library.

GCC style name mangling is used to generate function name signature, so only libraries compiled by gcc are supported.

## Wrapping a C++ class example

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

    from gxxtypes import *
    import ctypes
    
    @cxx_struct(virtual=False)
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
        x.struct.text = "Other text from python"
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
<tr><th>Type</th><th>gxxtypes representation</th><th>ctypes representation</th></tr>
<tr><td>void</td><td>t_void</td><td>None</td></tr>
<tr><td>void*</td><td>t_void.ptr()</td><td>c_void_p</td></tr>
<tr><td>char</td><td>t_char</td><td>c_char</td></tr>
<tr><td>char*</td><td>t_char.ptr()</td><td>POINTER(c_char)</td></tr>
<tr><td>char&</td><td>t_char.ref()</td><td>POINTER(c_char)</td></tr>
<tr><td>const char*</td><td>t_char.const().ptr()</td><td>POINTER(c_char)</td></tr>
<tr><td>const char&</td><td>t_char.const().ref()</td><td>POINTER(c_char)</td></tr>
<tr><td>signed char</td><td>t_signed_char</td><td>c_char</td></tr>
<tr><td>unsigned char</td><td>t_unsigned_char</td><td>c_char</td></tr>
<tr><td>short</td><td>t_short</td><td>c_short</td></tr>
<tr><td>unsigned short</td><td>t_unsigned_short</td><td>c_ushort</td></tr>
<tr><td>int</td><td>t_int</td><td>c_int</td></tr>
<tr><td>unsigned int</td><td>t_unsigned_int</td><td>c_uint</td></tr>

<tr><td>long</td><td>t_long</td><td>c_long</td></tr>
<tr><td>unsigned long</td><td>t_unsigned_long</td><td>c_ulong</td></tr>

<tr><td>long long</td><td>t_long_long</td><td>c_longlong</td></tr>
<tr><td>unsigned long long</td><td>t_unsigned_long_long</td><td>c_ulonglong</td></tr>
<tr><td>UserClass</td><td>UserClass</td><td>Structure</td></tr>
<tr><td>UserClass*</td><td>UserClass.ptr()</td><td>POINTER(Structure)</td></tr>
<tr><td>UserClass&</td><td>UserClass.ref()</td><td>POINTER(Structure)</td></tr>
<tr><td>const UserClass*</td><td>UserClass.const().ptr()</td><td>POINTER(Structure)</td></tr>
<tr><td>const UserClass&</td><td>UserClass.const().ref()</td><td>POINTER(Structure)</td></tr>

</table>
