# Definitions

    class TestClass(unittest.TestCase):
        """Class docstring."""
        def test_method(self):
            """Method doctring"""

# Rules
1. Test method should test single functionality.
1. Tests should include race conditions (thread safety).
1. Tests should include testing whether a correct exception(s) were raised.
1. Test's name should be meaningful/descriptive.
1. Test classes and methods should have doc-strings (at least a one-liner).
1. To make tests more readable we restrict the number of methods in one class to 15.
1. We advise creating pull requests at least one per day.
1. Pull requestor should ask for a review.

<b The goal is to achieve 100% coverage! /b>