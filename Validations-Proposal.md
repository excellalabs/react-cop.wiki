Below you'll find the React Community of Practice's first official suggestion to the account. We researched 4 different options for form validations and evaluated them against a set of criteria we established that can be found below. While we have 1 top suggestion, the other options should still be looked at depending on your situation. 

- [Criteria](#criteria)
- [Summary of Results](#summary-of-results)
  - [Top General Suggestion: Formik](#formik)
  - [Second General Suggestion: Calidation](#calidation)
  - [Redux Suggestion: Redux Forms](#redux-forms)
  - [Prototyping Suggestion: Custom Validations](#custom-validations)
## Criteria
### Must haves
- Criteria reuse
- Flexible/customizable
- Conditional validations
- Composable
- 508 Compliant

### Nice to haves
- Instant feedback
- Easy to style
- Integration w/ state management
- File upload
- Documentation
- User base

## Summary of results
### Formik
Based on our criteria, Formik resulted in our top choice. If you're starting a new form, we decided this was the best choice from the options we researched. Formik stood out because its integration with Yup allowed us to handle various and complicated validations while easily displaying validation errors. It also already had built-in functionality to handle form logic such as onChange, onBlur, touched, dirty, and more. Also, you can add Formik to your application incrementally making it easier to integrate with. On top of all of this, it has a large user base with strong documentation making it easy to find various implementation questions. 
[Formik Notes](#formik-notes)

### Calidation

### Redux Forms

### Custom Validations

#### Formik Notes

- Criteria reuse – 10
  - reusable methods and event handlers 
  - use Yup validation schemas or customized validation functions anywhere
- Flexible/customizable - 10
  -	You can do it all 
- Conditional validations - 10
  - Yup.when provides validation on conditionally displayed fields
- Composable
  - An entire Formik form acts as a normal React component
- 508 Compliant
  - this would be done outside of formik. Formik doesn’t help with 508 compliance or take away from it
- Instant feedback
  - onChange -> handleChange, onBlur -> handleBlur
  - these methods can hook into formik to run on each of the lifecycle methods
- Easy to style
  - Normal components, just as easy as normal React components
- Integration w/ state management
  - According to our prophet Dan Abramov, form state is inherently ephemeral and local, so tracking it in Redux (or any kind of Flux library) is unnecessary
- File upload
  - https://hackernoon.com/formik-handling-files-and-recaptcha-209cbeae10bc
- Documentation
  - https://jaredpalmer.com/formik/
  - https://github.com/jquense/yup
  - https://github.com/jaredpalmer/formik/issues/41
  - https://keyholesoftware.com/2017/10/23/the-joy-of-forms-with-react-and-formik/
  - https://jaredpalmer.com/formik/users
  - https://github.com/jaredpalmer/formik
  - https://hackernoon.com/painless-react-forms-with-formik-e61b70473c60
  - https://mead.io/formik/?utm_source=github&utm_campaign=formikrepo


