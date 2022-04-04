# Common Tools Across Modules
Here is a list of tools that we will use as a standard way to create our content.

## Colab: to execute the code
All the content that is being hosted on the DSECOP Github should be executable on Google Colab. Each notebook should have a Colab link on the top that can guide people from GitHub to a Colab sandbox notebook.

## git-lfs.github.com: for sharing large datasets required to run the modules
Git Large File Storage (LFS) replaces large files such as audio samples, videos, datasets, and graphics with text pointers inside Git, while storing the file contents on a remote server like GitHub.com or GitHub Enterprise: https://git-lfs.github.com/ 

## pandas/numpy: for data manuplation
When applicable, the data should be stored as a `pandas` `DataFrame` with a standard name. Please the best practices page for naming conventions. 

## matplotlib/seaborn/plotly: for data visualization
Visualizations should be intuitive and follow data visualization best practices such as
- charts should be clear and communicate information in an efficient way
- charts should include title/labels/readable axes/legends when applicable 

## Bokeh: for interactive visualizations

## scikit-learn: for classical predictive ML algorithms

## TensorFlow 2/keras: for deep learning algorithms