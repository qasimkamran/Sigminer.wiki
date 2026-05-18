This page is a practical, hands-on implementation of several integration steps outlined in the [starter wiki page](https://github.com/qasimkamran/Sigminer/wiki/). We will clone the SQLite codebase and integrate Sigminer into it. To demonstrate a successful integration, we will add a simple BPF trace-script generator as a tool within SQLite’s codebase.

To start we have cloned sqlite and also cloned Sigminer internally, the following commands were run in sequence to get set up here:

```
git clone https://github.com/sqlite/sqlite.git
cd sqlite
git clone https:/github.com/qasimkamran/Sigminer.git external/Sigminer
```

Now that we have our files where we want them, let us first create an empty C file in the `tool/` directory where the repository intends for us to put these supplementary utility files. We have created `tool/bt_gen.c` and left it empty.

Now before we started developing, we need to integrate Sigminer into the build system for this project and also include our file to build. For this project, `main.mk` is the main `Makefile` we should use after running a `./configure` in project root.

I have firstly copied over the same template that the reference wiki provided me to the bottom of this file and then modified it to achieve this:

```
CXX ?= c++
SIGMINER_DIR ?= $(TOP)/external/Sigminer
SIGMINER_BUILD ?= $(SIGMINER_DIR)/build
SIGMINER_LIB = $(SIGMINER_BUILD)/libsigminer.a
SIGMINER_CPPFLAGS = -I$(SIGMINER_DIR)/include
SIGMINER_LDFLAGS = -L/usr/lib/llvm-14/lib -lLLVM-14 -lstdc++

bt_gen$(T.exe): $(TOP)/tool/bt_gen.c $(SIGMINER_LIB)
	$(CXX) $(T.cc.sqlite.extras) $(SIGMINER_CPPFLAGS) -o $@ \
		$(TOP)/tool/bt_gen.c $(SIGMINER_LIB) $(SIGMINER_LDFLAGS)

$(SIGMINER_LIB):
	cmake -S $(SIGMINER_DIR) -B $(SIGMINER_BUILD) -DBUILD_TESTING=OFF
	cmake --build $(SIGMINER_BUILD)

xbin: bt_gen$(T.exe)
```

For the SQLite integration, we did not try to merge Sigminer into SQLite’s normal C build rules or core library. Instead, we added a new standalone
tool target to main.mk and linked that tool against a separately built libsigminer.a.

CXX ?= c++ was added because SQLite’s build is primarily C-oriented, but Sigminer itself is implemented in C++. Even though bt_gen is a C source
file using the C ABI, the final executable still links against a C++ static library, so using the C++ linker driver is the safest choice.

SIGMINER_DIR ?= $(TOP)/external/Sigminer reflects the layout we used in this codebase. Sigminer was vendored under external/, so we point the build
at that in-tree copy rather than assuming a system install or sibling checkout. SIGMINER_BUILD ?= $(SIGMINER_DIR)/build keeps Sigminer’s CMake build
artifacts contained inside its own subtree.

SIGMINER_LIB = $(SIGMINER_BUILD)/libsigminer.a names the actual static library produced by the Sigminer build. SQLite’s new tool target depends on
that archive, so make bt_gen will first ensure Sigminer has been built.

SIGMINER_CPPFLAGS = -I$(SIGMINER_DIR)/include adds Sigminer’s public headers to the compile step. Even though the new tool is written in C, it still
needs access to sigminer/sigminer_c.h, which lives under include/.

SIGMINER_LDFLAGS = -L/usr/lib/llvm-14/lib -lLLVM-14 -lstdc++ was necessary because linking libsigminer.a alone is not enough. Sigminer depends on
LLVM and is implemented in C++, so the final binary must also link the LLVM library and the C++ runtime. In this SQLite integration we hardcoded the
LLVM 14 location because that matched the local environment and avoided using GNU-make-specific $(shell ...) logic inside main.mk.

The bt_gen$(T.exe) rule adds the actual SQLite-side executable. We pointed it at $(TOP)/tool/bt_gen.c, which is the minimal C wrapper that uses
Sigminer’s C ABI. The recipe uses $(CXX) for the final link, includes SQLite’s existing $(T.cc.sqlite.extras) flags so the target fits into the
surrounding build environment, adds Sigminer’s include path, then links the tool source, libsigminer.a, and the required LLVM/C++ link flags.

The $(SIGMINER_LIB) rule is what makes the nested Sigminer build happen. We invoke CMake on the vendored external/Sigminer tree and build it in
place. The important customization here is -DBUILD_TESTING=OFF. Without that, Sigminer’s default CMake configuration also enables its test setup,
which pulls additional dependencies through FetchContent. For SQLite, we only needed the library itself, so disabling tests made the integration
simpler and avoided unrelated build-time fetch behavior.

Finally, xbin: bt_gen$(T.exe) hooks the new tool into SQLite’s existing “extra binaries” grouping. That makes bt_gen behave like the other
standalone utilities in this tree rather than existing as an isolated one-off rule.

In short, the adjustment for SQLite was: vendor Sigminer under external/, build it as its own CMake-managed static library, consume only its public
C ABI from a small C tool under tool/, and link that tool explicitly with the C++ and LLVM dependencies Sigminer requires.

We are nearly there.
