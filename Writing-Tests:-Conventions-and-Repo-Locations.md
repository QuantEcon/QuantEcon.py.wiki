Writing Tests for quantecon
----------------------------

The quantecon package uses the [Nose](https://nose.readthedocs.org/en/latest/) package for managing project test suites and test cases. Despite the ability for automatic test discovery within the repository, this project adheres to certain conventions to facilitate the ease of maintenance and management of test cases etc. The conventions are as follows:

1. The location of test ``.py`` files is: ``quantecon/tests/``
2. Test Files should be prepended with ``test_`` followed by module name (i.e. tests for asset_pricing.py should be found in ``tests/test_asset_pricing.py``)
3. Test Files may contain ``unittest`` classes such as ``class Name(unittest.TestCase):`` or ``class Name(unittest.TestSuite):``  and/or simpler ``def test_function()`` definitions which are made available by the [Nose Package](https://nose.readthedocs.org/en/latest/).

References
----------
1. [Nose Documentation](https://nose.readthedocs.org/en/latest/) 
2. [Unittest Documentation](https://docs.python.org/2/library/unittest.html)
3. [Writing Tests with Nose](https://nose.readthedocs.org/en/latest/writing_tests.html)

Custom Assert Logic
-------------------
If customized comparison logic is required for any tests, these should be added to ``quantecon/util/testing.py`` and imported into the test file (``from quantecon.util.testing import assert_function``) to maintain a central collection of required comparison functions. 

Some useful assert functions are also available from ``numpy.testing`` and ``pandas.util.testing``

1. [Numpy Testing API](http://docs.scipy.org/doc/numpy/reference/routines.testing.html)
2. [Pandas Testing API](https://github.com/pydata/pandas/blob/master/pandas/util/testing.py)