# Needs
- Interact with form objects, not HTML
- Define forms corresponding to a particular entity
- Pass an entity to such form to edit it, or no model to create it
- Form validation rules
- Be able to create different field types to add them easily

#Proposal
- Symfony form component?
- Too heavy?

- 1 class form
- That takes one model
- loop on each model field, and foreach get typeClass to load via dependency injection
- Each type class would have a render method

Validation
- Creation of a validation class with several methods
- for each field, specify which methods to call. All called methods need to return true for the field to be considered valid