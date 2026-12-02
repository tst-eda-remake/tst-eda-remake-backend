# Domain model and rules

## Questions, tests, and topics

- A question has a unique title, difficulty (`Fácil`, `Média`, `Difícil`, or `Indeterminada`), description, optional restriction, input/output formats, and a resolution path.
- A question can reference multiple topics; a topic can belong to multiple questions. When creating a question, the service resolves all supplied topic IDs first and rejects the request with `TopicNotFoundException` if any ID is missing. The relation is assigned on create.
- Question updates apply only fields present in the request (`exclude_unset=True`). The update schema currently has no topics field, so it cannot modify topic membership through this service.
- Tests belong to one question and contain input, expected output, and an `is_public` flag. Question reads default to omitting the `tests` field. With `tests=true`, the service includes tests but filters out every test where `is_public` is false. This is a response-view rule, not an access-control rule.
- Test create requires a `question_id`, but `TestService.save_test` does not explicitly check that the referenced question exists; persistence/database constraints are the effective guard. TODO: confirmar desired API behavior for tests referencing a missing question.

## Users and identity

- Firebase token identity is authoritative for local user UID and email on signup; profile fields come from the request, while `role` comes from decoded token data (default empty string if absent).
- The local user key is constrained to exactly 28 characters, matching the Firebase UID assumption in the model. Email is unique. `initial_semester` must have exactly six characters at the database layer; the model does not validate its specific format.
- User profile updates replace first name, last name, initial semester, and course semester. They do not update email, UID, or role.
- The service detects duplicate signup through repository insert failure and reports a conflict; the repository catches integrity errors generally, so not every such failure is necessarily a duplicate. TODO: confirmar whether signup should distinguish duplicate email/UID from other persistence failures.

## Authorization and access

- The question API requires a valid Firebase Bearer token at router level. That requirement authenticates callers but does not implement role-based authorization.
- Topic and test endpoints currently have no active `verify_token` router dependency. User deletion also has no role check despite a comment that it should be admin-only. TODO: confirmar intended authorization policy for these endpoints.

## Error behavior

The registered exception handlers return 404 for missing question, topic, test, or user; 409 for a duplicate-user exception; and 400 for question persistence failure. Other service failures are not uniformly translated: topic create/update may return `None`, and repository methods sometimes reduce database errors to `False`.
