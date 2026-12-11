# FA Management System – Testing

Manual test suite for the **Class Management** module of FA Management System, a web application used to manage training classes at a training center.

## Scope

| Screen | Use case | Detailed test cases |
|---|---|---|
| Class Listing | Search, filter, paging | 84 |
| Create / Update Class | UC3, UC4 | 280 |
| **Total** | | **364** |

Out of scope: Candidate Management, Trainee Management, Reports.

## Approach

1. Analyzed the requirement specification and mockups to identify test conditions.
2. Wrote high-level test cases (65 for Class Listing, 204 for Create / Update Class).
3. Expanded them into detailed test cases with steps and expected results.
4. Logged unclear or conflicting requirements in a Q&A sheet (45 questions), each with a suggested answer for the BA to confirm.

**Test types:** GUI, functional, database verification (SQL).
**Techniques:** Boundary Value Analysis, Equivalence Partitioning, Error Guessing.

## Repository structure

```
├── NguyenPhucAn_2202_TestCase.xlsx
└── README.md
```

| Sheet | Content |
|---|---|
| High Level TC_Class Listing | High-level test cases for Class Listing |
| Low Level TC_Class Listing | Detailed test cases for Class Listing |
| High Level TC_Class Add&Edit | High-level test cases for Create / Update Class |
| Low Level TC_Class Add&Edit | Detailed test cases for Create / Update Class |
| Q&A | Requirement questions with suggested answers |

## Test case format

ID, description, procedure, expected output, dependency, result, test date, note.

## Notes

- Table and column names in the SQL checks are assumptions and need to be adjusted to the real database schema.
- Test execution status: not started. Results will be updated after execution.
- The requirement specification belongs to its owner and is not included in this repository.

## Author

Nguyen Phuc An
