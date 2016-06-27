# Needs
- Entity definition with its private properties and getters / setters
- Annotations (ORM, more?)

# Proposal
- Following the minimum responsibility principle, that should be the only things we have in there.
- Other logic will either be in a service or in a repository.
- Validation or form definition won't take place in the Model, we'll do that elsewhere, either from config files or dedicated classes.