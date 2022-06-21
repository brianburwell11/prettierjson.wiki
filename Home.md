Module prettierjson
===================
# prettierjson

[![made-with-python](https://img.shields.io/badge/Made%20with-Python-1f425f.svg?style=flat-square)](https://www.python.org/)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg?style=flat-square)](https://github.com/psf/black)
[![Github release](https://img.shields.io/badge/release-0.2.0-blue.svg?style=flat-square)](https://github.com/brianburwell11/prettierjson/releases/tag/0.2.0)
[![Documentation](https://img.shields.io/badge/-Documentation-2980b9.svg?logo=readthedocs&labelColor=2980b9&logoColor=FFFFFF&style=flat-square)][documentation]

Generate prettier and more compact JSON dumps

## Installation

**prettierjson** can be installed directly from the GitHub repository using one of these commands:

```sh
pip install git+ssh://git@github.com/brianburwell11/prettierjson.git@master
```

```sh
poetry add git+ssh://git@github.com/brianburwell11/prettierjson.git#master
```

## Usage

<!-- add simple usage instructions here  -->

<!-- links -->
[poetry]: https://python-poetry.org/docs/
[changelog]: docs/CHANGELOG.md
[documentation]: https://github.com/brianburwell11/prettierjson/wiki

Sub-modules
-----------
* prettierjson.prettierjson

Functions
---------

    
`dumps(obj, indent=2, max_line_length=80)`
:   Renders JSON content with indentation and line splits/concatenations to fit max_line_length.
    
    Only dicts, lists and basic types are supported
    
    Parameters
    ----------
    obj : dict, list, tuple, str
        A python object to be converted to JSON
    indent : int, optional
        How many spaces to use as an indent before nested keys. Default is 2
    max_line_length : int, optional
        How many characters to limit a single line to before wrapping to the next line. Default is 80 characters
    
    Returns
    -------
    str
        A representation of the JSON to be piped to a .json file