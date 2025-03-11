# Install OMPL Python bindings on macOS

The [binary distributions](https://ompl.kavrakilab.org/installation.html) for the
[Open Motion Planning Library](https://ompl.kavrakilab.org/index.html) on macOS do not include the
[Python bindings](https://ompl.kavrakilab.org/python.html). These need to be built from source.

#### Install brew dependencies:

```bash
brew install castxml
 ```

#### Set up an virtual environment

```bash
mkdir -p ~/.venv
/opt/homebrew/opt/python@3.13/libexec/bin/python -m venv --system-site-packages ~/.venv/ompl-3.13
. ~/.venv/ompl-3.13/bin/activate
```

#### Install `pyplusplus` from source:

```bash
. ~/.venv/ompl-3.13/bin/activate
git clone https://github.com/ompl/pyplusplus.git
cd pyplusplus
pip install -e .
```

#### Patch and install pygccxml from source:

```bash
. ~/.venv/ompl-3.13/bin/activate
git clone https://github.com/CastXML/pygccxml.git
cd pygccxml
git checkout v2.6.1
pip install -e .
```

Apply patch:

```diff
diff --git a/src/pygccxml/parser/source_reader.py b/src/pygccxml/parser/source_reader.py
index d864554..8ae63b9 100644
--- a/src/pygccxml/parser/source_reader.py
+++ b/src/pygccxml/parser/source_reader.py
@@ -149,6 +149,13 @@ class source_reader_t(object):
             if std_flag:
                 ccflags += std_flag
 
+            ccflags += (' '
+                + '-isysroot /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX.sdk'
+                + ' '
+            )
+
             if ccflags:
                 all_cc_opts = self.__config.compiler_path + ' ' + ccflags
                 cmd.append(
```

#### Build and install `ompl` and `py-ompl`:

```bash
. ~/.venv/ompl-3.13/bin/activate
mkdir -p ./ompl/build && cd ./ompl/build
cmake .. -DCMAKE_INSTALL_DIR=/opt/homebrew -DPYTHON_EXEC=$(which python3) -DOMPL_BUILD_PYBINDINGS=ON
make update_bindings
make ompl -j16
make py_ompl -j16
make all -j16
make install
```

Changes for Intel Macs:

Set `-DCMAKE_INSTALL_DIR=/usr/local` to install to `/usr/local` rather than  `/opt/homebrew`.


