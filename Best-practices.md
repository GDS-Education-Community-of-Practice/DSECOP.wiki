# Best practices
We will follow [the python style guide by Google](https://google.github.io/styleguide/pyguide.html) unless otherwise specified.

## Indentation
Indent your code blocks with 4 spaces.

## Naming conventions
`module_name`, `package_name`, `ClassName`, `method_name`, `ExceptionName`, `function_name`, `GLOBAL_CONSTANT_NAME`, `global_var_name`, `instance_var_name`, `function_parameter_name`, `local_var_name`.

Function names, variable names, and filenames should be descriptive; eschew abbreviation. In particular, do not use abbreviations that are ambiguous or unfamiliar to readers outside your project, and do not abbreviate by deleting letters within a word.

## File names
Files names should be capitalized words separated by an underscore. E.g, `Intro_to_Colab.ipynb`

## Colab link on the top
Create your module in a Colab notebook. When ready to push it to the repository follow these steps:
- From the file menu select: "Save a copy in GitHub"
- Log in to your GitHub account
- Select the DSECOP repo and the appropriate branch (avoid pushing to the main branch until the code review has been done)
- Provide the folder and file name under the "File path". E.g., `Intros/Intro_to_Colab.ipynb`
- Provide a meaningful commit message, summarizing your changes
- Check the box "Include a link to Colaboratory"