import os, sys

env = Environment(CPPPATH='.', LIBS=["SPIRV-Tools"])

if spirv_root := os.environ.get('SPIRV_TOOLS_ROOT', ''):
    env.Append(LIBPATH=[os.path.join(spirv_root, 'lib')])
    env.Append(CPPPATH=[os.path.join(spirv_root, 'include')])

if sys.platform.startswith('win'):
    env.Append(CXXFLAGS=['/std:c++20', '/O2'])
else:
    env.Append(CXXFLAGS=['-std=c++20', '-O2', '-Wall'])

conf = Configure(env)

if not conf.CheckLib('SPIRV-Tools') or not conf.CheckHeader('spirv-tools/libspirv.hpp', '<>', 'c++'):
    Exit('Error: SPIRV-Tools library not found')

env.Program(target='app', source=['src/main.cpp'])
