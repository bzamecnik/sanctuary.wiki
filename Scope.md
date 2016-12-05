> What the project should solve and what not?

We can leave organizing the experiments to `sacred` which already solves this problem well:

- store results of the experiment
- store its metadata
- make the experiment modular and parametrizable

What is out of scope of `sacred`, but still important?

- bind `keras` to `sacred`
  - store keras results to sacred
  - store the model
- retrieve the experiment info from storage
  - there's just plain MongoDB
  - API for retrieving the experiment data
- a UI to explore the results interactively
  - list the experiments
  - put them in groups, see experiments from a selected group
  - compare experiments
    - diff of configurations
    - results
- a task queue for running computationally-intensive experiments
  - submit many tasks
  - see the queue and it's progress
  - interactively reorder the queue
