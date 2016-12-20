The basic functionality can be coved by existing library called [sacred](https://github.com/IDSIA/sacred). It is good tool to configure experiments, run them and store the results and metadata. Since it's very focused and general it lack other functionality wanted by this project:

- view and analyze the results of existing runs
- run experiments within a job queue
- integration with Keras

There exist a few front-ends for the sacred MongoDB observer ([SacredBrowser](https://github.com/michaelwand/SacredBrowser) in Qt and [prophet](https://github.com/Qwlouse/prophet) in AngularJS, both are in very alpha state.

The functionality can be split into several modules with different responsibilities:

- sacred - configuring and running the experiment
    - observers - storing metadata and results to a storage (eg. MongoDB)
        - actually it can store to via the sacred-backend API
- sacred-keras
    - integration of Keras with Sacred
- sacred-backend
    - serving the results from the storage
    - possibly storing results/metadata to the storage
- sacred-frontend
    - viewing the results
    - analyzing the results - comparing runs
    - comparing inputs - parameters, source code
- sacred-job-queue
    - submitting experiment jobs to a queue
    - executing them
- sacred-job-queue-ui
    - observing and controlling the queue

The backend/frontend could be modular - with some general basic functionality and other optional functionality in form of plugins. Eg. the job queue or analysis of Keras models could be plugins.

The job queue can be useful for submitting many jobs for batch processing and then watching their status and controlling them interactively. Think of a very simple Hadoop JobTracker.

The backend can be written in Flask and frontend in AngularJS. The job queue can utilize [RQ](http://python-rq.org/), a Python job queue on top of Redis. The default storage of sacred is MongoDB.