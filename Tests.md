# Definitions

    class TestClass(unittest.TestCase):
        """Class docstring."""
        def test_method(self):
            """Method doctring"""

# Rules
1. Test method should test single functionality
1. Tests should include race conditions (thread safety)
1. Tests should include testing whether correct exceptions were raised
1. Test names should be meaningful/descriptive
1. Test classes and methods should have docstrings (at least a oneliner)
1. To make tests more readable we restrict the number of methods in one class to 15