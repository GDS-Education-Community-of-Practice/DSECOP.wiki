# Workflow

### Module folder
Each module will is contained in its own folder within the DSECOP repository. The only component of the module that might reside outside of this folder is the sample datasets required to run the notebooks.

### Branch
Each person should work on their own dev branch until the work is complete and peer-reviewed. The project editor will then merge the `dev` branch with `main`.

### Project ticket/issue
Each module is listed as an `issue` under the [DSECOP project](https://github.com/GDS-Education-Community-of-Practice/DSECOP/projects/1). Please keep your ticket updated and use that ticket to communicate with other people, including the reviewer of your module. 

### README.md
Each module/folder should contain a README.md file. This file should include sufficient information about what is this module about, and how one should approach it (i.e., if multiple notebooks reside in this module what the order is - notebooks should be also numbered: `01_intro_to_xyz.ipynb`). The following information should be included in the README file:
- **Author**
- **A summary** and one or two visualizations or graphics to describe the concept
- **What is included in this module?** The following topics are expected:
   * Lecture materials and hands-on lessons
   * Quizzes
   * Homework
   * (Optional) other materials
- **Which course(s) might these modules plug into?**
- **Physics and the data science learning goal(s)**
- **Estimated amount of time these might take a student to complete**
- **Estimated amount of time these might take a professor to teach**
- **Pre-requisites:** this section should provide what prior knowledge has been assumed in this module. This should either be from [the core prerequisites](https://github.com/GDS-Education-Community-of-Practice/DSECOP/wiki/Core-prerequisites) or other DSECOP modules. Any other concepts should be explained. A great way would be to create a `01_intro_to_xyz.ipynb` notebook and offer the required introduction. Physical concepts should be brief as our focus is on the methodology while providing additional references can guide the student to learn the concept. Up to 60% of the module can be spent on the introduction if needed.
- **Future steps** - This could include other modules, textbooks, or other useful resources.
- **References**

### File structure
Notebooks should be broken down into multiple if they get lengthy and when it is possible. In that case, a numbering format such as the following example should be used: `01_intro_to_xyz.ipynb`. Each notebook should be standalone and can rely on the previous notebooks or other content from the DSECOP repo. Notebooks should have a link to a Colab sandbox according to [this document](https://github.com/GDS-Education-Community-of-Practice/DSECOP/wiki/Best-practices#colab-link-on-the-top). 

### Notebook format
Each notebook should have the following information on the top:
- Title
- Author (name/email)
- Date created
- Date updated (this will be only applied to major updates)
