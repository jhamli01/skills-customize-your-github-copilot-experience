# 📘 Assignment: Testing Python Programs with pytest

## 🎯 Objective

Practice writing automated tests with pytest to check normal behavior, boundary cases, and invalid input. Use test results to find and fix bugs in a small Python gradebook.

## 📝 Tasks

### 🛠️ Create the Gradebook and First Tests

#### Description

Create `gradebook.py` with an `average_score(scores)` function and a `letter_grade(score)` function. Then create `test_gradebook.py` and use pytest to check that both functions work with typical scores.

#### Requirements

Completed program should:

- Make `average_score(scores)` return the arithmetic mean of a non-empty list of scores
- Make `letter_grade(score)` return `A` for 90–100, `B` for 80–89, `C` for 70–79, `D` for 60–69, and `F` for 0–59
- Include tests for typical inputs to both functions
- Run the tests with `pytest -q`

### 🛠️ Test Edge Cases and Fix Bugs

#### Description

Add tests for grade boundaries and invalid inputs. Use pytest’s exception-checking tools to verify that invalid data is handled consistently, then update your functions until all tests pass.

#### Requirements

Completed program should:

- Test scores at the grade boundaries, including 59, 60, 69, 70, 79, 80, 89, 90, and 100
- Make `average_score([])` raise a `ValueError`
- Make `average_score(scores)` raise a `ValueError` if any score is below 0 or above 100
- Make `letter_grade(score)` raise a `ValueError` if the score is below 0 or above 100
- Use `pytest.raises(ValueError)` to test the invalid-input behavior
- Pass all tests when run with `pytest -q`