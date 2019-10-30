Prerequisites:

- Install Python3
- Install development dependencies: `pip install -r dev-requirements.txt`
- Install package dependencies: e.g., sqlalchemy, etc. (see the README)

To run `pytests`, you'll want to install the `rdbms-subsetter` package in "editable" mode ([as mentioned in pytest's docs](https://docs.pytest.org/en/latest/goodpractices.html#install-package-with-pip), this sets up a link to this package so you can continue editing & running tests "live" without repeatedly re-installing it after every change):

- `pip install -e .`

Run the tests:

- `pytest`

If everything passes, you can start hacking on the code.

