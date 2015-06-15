Changelog
=========

#### 1.1.0

* Added support for user-defined highlight groups
* Fixed issue with tabs switching in INSERT mode

#### 1.0.0

* Implemented ignored patterns
* Removed highlighting of trailing spaces in current line when in Insert mode
* Improved order of highlights

#### 0.7.1

* Fixed issue with highlighting after colorscheme change

#### 0.7.0

* Implemented style errors fixing (experimental)
* Added commands to enable/disable filestyle globally
* Fixed highlighting of the EOL
* Fixed disabling filestyle for specific buffers

#### 0.6.1

* Fixed compatibility with other plugins when Vundle is used

#### 0.6.0

* Added option to ignore certain file types
* Changed `:FileStyleDeactivate` to turn off highlighting in all windows of the
  current buffer
* Added highlighting of control characters

#### 0.5.2

* Fixed the `undefined variable filestyle_active` error

#### 0.5.1

* Added commands to enable/disable filestyle
* Fixed several bugs
* Changed highlighting to use distinct colors for different violations of
  buffer settings

#### 0.5.0

* Added highlighting of trailing spaces
* Added highlighting of incorrect indentation
