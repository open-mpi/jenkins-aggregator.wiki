Initial UML design (right-click and view to enlarge):
![Jenkins Aggregator model and view UML](https://github.com/open-mpi/jenkins-aggregator/wiki/AggregatorClasses1.png)

Note that [Django](https://www.djangoproject.com/), as a Python tool, is module-based and not strictly object-oriented; where necessary, modules are depicted as pseudo-classes for convenience sake, as are HTML template files. Components related solely to the back-end admin site are depicted in blue for clarity. This diagram is primarily concerned with the model and view portions of the aggregator, and does not address communication with contributor Jenkins servers or GitHub.

Initial rough sketches of frontend website design:
![Aggregator homepage design](https://github.com/open-mpi/jenkins-aggregator/wiki/AggregatorWebdesignHome.png)
![Aggregator commit and result set detail page designs](https://github.com/open-mpi/jenkins-aggregator/wiki/AggregatorWebdesignDetail.png)
![Aggregator archive page design](https://github.com/open-mpi/jenkins-aggregator/wiki/AggregatorWebdesignArchive.png)