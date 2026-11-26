<div align="center">

# Unit Testing, Coverage and Quality

### BD Tourist Guide

</div>

The project did not have an automated test suite, so we added **19 Django tests** in `accounts/tests.py`. They cover traveler registration, search and booking form validation, date-range limits, review inputs, and pending-booking expiry. All 19 tests passed. Coverage.py measured **72%** combined statement and branch coverage across the selected forms, models, and service modules.

| Tests added | Tests passed | Combined coverage |
|:---:|:---:|:---:|
| **19** | **19** | **72%** |

---

## Contents

1. [Tools and execution](#tools-and-execution)
2. [Test run evidence](#test-run-evidence)
3. [Coverage results](#coverage-results)
4. [Representative test cases](#representative-test-cases)
   - [Normal cases](#normal-cases) · [Boundary conditions](#boundary-conditions) · [Invalid inputs](#invalid-inputs) · [Exceptional situations](#exceptional-situations)
5. [Quality assessment and next coverage work](#quality-assessment-and-next-coverage-work)

---

## Tools and execution

Tests use Django’s built-in test runner and `unittest`-style `TestCase` assertions. Coverage.py 7.17.4 records executed statements and branch paths. The suite runs against Django’s isolated in-memory test database.

The command-output figures are formatted excerpts transcribed from the recorded tool output.

**Commands:**

```bash
python manage.py test accounts.tests --verbosity 1
coverage run --branch --source=accounts manage.py test accounts.tests
coverage report --include=accounts/forms.py,accounts/models.py,accounts/services.py
```

---

## Test run evidence

<div align="center">

<img width="1600" height="350" alt="django_test_output" src="https://github.com/user-attachments/assets/ebd6c18b-3e0b-4ddc-9f6c-dfae0593ccb9" />
*Figure 11.1 Test-run output showing all 19 tests passing.*

</div>

---

## Coverage results

| Production module | Statements | Coverage |
|:---|:---:|:---:|
| `accounts/forms.py` | 209 | 62% |
| `accounts/models.py` | 122 | 89% |
| `accounts/services.py` | 27 | 94% |

**Selected-module total: 72% combined coverage** (358 statements, 81 missed; 68 branch paths, 10 partially covered).

<div align="center">

<img width="1600" height="390" alt="coverage_report" src="https://github.com/user-attachments/assets/36e4825c-759b-4c8b-99bd-db6da546042c" />
*Figure 11.2 Coverage.py output for the selected production modules.*

</div>

> **Scope note:** the reported percentage covers `accounts/forms.py`, `accounts/models.py`, and `accounts/services.py` only. Views, templates, and end-to-end browser interactions are not included, so 72% is not whole-project coverage.

---

## Representative test cases

The tests below are grouped by the type of behavior they verify. The complete test suite is in `accounts/tests.py`.

### Normal cases

- **`test_valid_registration_normalizes_email_and_saves_unverified_traveler`**: Checks valid registration, lowercase email normalization, traveler role, password hashing, and the unverified initial state.
- **`test_empty_filters_are_valid_for_unfiltered_search`**: Checks that a search with no filters is accepted when the view supplies the default rating sort.
- **`test_one_day_trip_and_minimum_group_size_are_valid`**: Checks that a one-day booking with the minimum group size of 1 is accepted.
- **`test_maximum_group_size_is_valid`**: Checks that the allowed maximum group size of 100 is accepted by the form.
- **`test_lowest_and_highest_ratings_are_valid`**: Checks valid review ratings at both ends of the 1-to-5 scale.

### Boundary conditions

- **`test_exactly_90_inclusive_availability_days_are_allowed`**: Checks the maximum allowed 90 calendar days, counting both start and end dates.
- **`test_91_day_availability_range_is_rejected`**: Checks that one day beyond the allowed range is rejected.
- **`test_request_at_24_hour_boundary_expires_and_notifies_once`**: Checks that a pending request expires at exactly 24 hours, is timestamped, and sends only one notification.
- **`test_request_one_second_before_expiry_remains_pending`**: Checks the just-before-expiry boundary so the service does not expire a request early.
- **`test_group_sizes_outside_allowed_bounds_are_rejected`**: Checks both sides of the group-size limits: 0 and 101 are rejected.

### Invalid inputs

- **`test_duplicate_email_is_rejected_case_insensitively`**: Checks duplicate email detection even when the submitted email uses different letter casing.
- **`test_mismatched_password_confirmation_is_rejected`**: Checks that differing password and confirmation values produce a field error.
- **`test_minimum_price_greater_than_maximum_is_rejected`**: Checks cross-field validation for an invalid price range.
- **`test_past_trip_date_is_rejected`**: Checks that search does not accept a trip date before today.
- **`test_end_date_before_start_date_is_rejected`**: Checks date-order validation on a booking request.
- **`test_malformed_date_is_rejected_without_exception`**: Checks that unparseable date input returns a form error rather than crashing.
- **`test_out_of_range_rating_and_short_review_are_rejected`**: Checks an invalid rating and review text below the minimum length.

### Exceptional situations

- **`test_non_pending_old_request_is_not_changed`**: Checks that an old confirmed booking is not overwritten by the expiry service.
- **`test_failed_email_delivery_does_not_restore_expired_request`**: Simulates the email backend returning zero; the booking remains expired and the service logs a warning.

---

## Quality assessment and next coverage work

The suite combines ordinary successful inputs with values at limits, just-over-limit values, malformed data, cross-field errors, database state transitions, and a simulated notification failure. The in-memory database keeps tests isolated from the project’s development database. The main gap is view coverage: add Django client tests for registration and verification pages, guide search results, booking submission and authorization, and guide request decisions before treating this as comprehensive coverage.
