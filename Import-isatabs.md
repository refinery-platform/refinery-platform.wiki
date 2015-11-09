> This guide describes how to import multiple isatab archives at once.

# Command

```bash
./manage.py process_isatab <username> <isatab directory or file>
```

For all available options see `./manage.py process_isatab -h`.

```bash
Usage: ./manage.py process_isatab [options] 


    Takes the directory of an ISA-Tab file as input, parses, and inputs it into
    the database

Usage: python manage.py process_isatab <username> <isatab
    directory or file> [--base_pre_isa_dir <base pre-isatab directory or file>
    --public --file_base_path <base path if file locations are relative>]

    

Options:
  -v VERBOSITY, --verbosity=VERBOSITY
                        Verbosity level; 0=minimal output, 1=normal output,
                        2=verbose output, 3=very verbose output
  --settings=SETTINGS   The Python path to a settings module, e.g.
                        "myproject.settings.main". If this isn't provided, the
                        DJANGO_SETTINGS_MODULE environment variable will be
                        used.
  --pythonpath=PYTHONPATH
                        A directory to add to the Python path, e.g.
                        "/home/djangoprojects/myproject".
  --traceback           Print traceback on exception
  --base_pre_isa_dir=BASE_PRE_ISA_DIR
  --file_base_path=FILE_BASE_PATH
  --public              
  --version             show program's version number and exit
  -h, --help            show this help message and exit
```