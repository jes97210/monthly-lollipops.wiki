# Outline

A plot of tasks/jobs, presented in a 3 month view. These tasks/jobs belong to parent groups (which are not tasks themselves).

# General Tasks

1. Initialize skeleton file.

1.1. create index.html file and add needed html elements.

1.2. import d3.js

2. Set up data import.
2.1. Decide on required csv columns and their names. Current data requirements are:
* Job/Task identifier.
* Group identifier.
* Timestamps for each stage.
2.1.1. Document the required columns on the README.txt
2.2. Add an example csv to work/test with.
2.3. Import the csv into the index.html using d3.

3. Draw the Graph (no data points)
3.1. Create SVG drawing space and container for plot. Determine what that size is.
3.2. Create x axis.
3.2.1. Ticks are by day. The days are not labelled.
3.2.2. Graph shows 3 months, and includes a dark vertical line to separate the days of one month from the other. The months are labelled.
3.3. Add a drop-down to select the centre (or second) month to display.
3.3.1. Months to choose from are based on the imported data.
3.3.2. Graph will change once the user chooses a month from the drop-down.

4. Draw data on the Graph
4.1. Draw a line that represents the time a job/task ID took.
4.2. Add circles for each stage change. This includes one at the beginning of the line, to indicate when it started.
4.3. Order the lines so that the oldest job, in terms of WHEN IT STARTED, is at the top of the graph (y axis), and then go in order of time started until the newest started job/task is at the bottom of the graph (y axis). This should only be done for the jobs/tasks that show up in the displayed 3 month span.
4.4. Group the lines displayed by the group id.

# "Would Like to Have" tasks

* Color the lines by "stage".
* Mousing over a job line will show what job id that is.
* Mousing over a stage circle will show what timestamp that circle is at.

