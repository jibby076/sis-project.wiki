# Testing Notes

Run everything inside the container:

```
./scripts/test.sh
```

- **10 unit tests:** ID, name, department and email validation, and the
  command-line option parser. No database needed.
- **8 integration tests:** add and list, duplicate ID, duplicate email,
  partial update, update of an unknown ID, rollback of a failed update, delete,
  delete of an unknown ID.

Integration tests only use rows with an ID of 2000000000 or higher and delete
them afterwards, so real data is never touched.

The rollback test is my favorite: it changes a name and then an email that
already exists in one update, and checks that the name change was undone too.

CI runs the same tests on every push and pull request.
