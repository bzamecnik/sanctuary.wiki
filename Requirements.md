# Requirements

## Some non-functional requirements

It should be at least possible to handle this kind of situation:

- train models written in Keras/TensorFlow
- training on a GPU
- my usecases/datasets: audio, ~ MBs-GBs in size
- 10s-1000s of models
- low operational price
- possible to run on own hardware or on some cloud VM instance

## What to do with the tool?

- we can create a model definition
  - including the dataset
- web can submit the model for training
  - every trained model should be uniquely identified and not modifiable afterwards
- after the model is trained we can see the evaluation results
- we can see the list of models
- for each model we can retrieve information about its dataset, input parameters, architecture and evaluation results
  - we should be able to tie the results to the inputs
- we can export any submitted model so that we can make predictions with it
- we can group models together
  - eg. the same task, or variants of some experiment
  - the same signature for inputs/outputs
- the models submitted for training should be processed asynchronously
- we can submit multiple models to be processed
- we can create new model by forking an existing one
  - continue training for more epochs
  - just another run
  - modify some parameters - other compatible dataset, other parameters
- we can make multiple runs of the same model and compute the statistics
  - eg. min/mean/std/median/max loss
- we can see the progress of training
  - state of the task queue
  - progress of an individual model
- we can reorder the task queue manually
- we can stop the job execution
- we can delete unwanted models
- we can annotate all the models
  - why we chose the input parameters?
  - how were the results?
- we can retrieve the information about timing any jobs
- we can see some kind of leaderboard of models in one group
  - which models are good, which are bad?