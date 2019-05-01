# Suggestion Results
## New app
We suggest starting out a new project using Typescript because of the following reasons:
- Reduces bugs
- Faster feedback loop
- Developer friendliness
- Small learning curve
- Good support and documentation

## Existing app
- Easy to migrate file by file
- Good tech debt to take on
- Makes transitioning to another team better/easier

## General reasons
- good for junior devs starting out
- Makes code review easier

# Notes
Reasons not to use Flow/PropTypes options
- PropTypes doesn't give you immediate feedback
- Flow has limited support and difficult to setup

*Criteria*
Why?/Value added // Appropriateness
 - Good when interfacing with another statically typed language
 - 15% less bugs (link in USCIS slack)
 - Good VS Code integrations
 - Promotes Dependable Refactoring
 
Conversion/migration effort
 - Don't need to convert every file (root level config file)
 - Can start where you need it the most and expand from there
 - Compiles to Javascript at the end of the day
 - Whole guide for converting your React project to use Typescript
 - Can "dial-in" the strictness of when Typescript will fail to compile to JS
 
Learning curve
 - Minimal
 - Understanding of statically typed language, but no additional learning requirements
 - Mostly configuration
 
Documentation
 - Tons of resources
 - Maintained by Microsoft
 - 48K + stars on Github
 
Pain points
 - Using in conjunction with React might results in slower compiling (flow might be better)
 - Increase overall project by 22% (Hackernoon: Why I no longer use Typescript with React ... LINK IN USCIS)
 - JS Doc might be an alternative (?) Only for VS Code
 - Does not guarantee that everything will work at runtime, just a compiler
 - Testing overrides will need to be configured
 - Flow will have more React support (made by FB)
 
Non-trivial issues/errors
 - Converting a project will require you to hook up modules to TS - most modules don't have documentation or support for types in Javascript
