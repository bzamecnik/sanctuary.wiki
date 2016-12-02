# Motivation

> Why a tool to manage training of ML models?

TL;DR: Since it's useful for finding good models efficiently, doing that by hand is time-consuming and error-prone and commercial ML-as-a-service (MLaaS) are either not suitable or very pricey.

I feel there's a big gap between ML tutorials and practical ML process, including MLaaS.

## Model training by hand

In most tutorials we learn how to prepare data and train one or few models in the framework of choice (scikit-learn, TensorFlow, Keras, whatever). Usually it's in a Jupyter notebook or a plain script. This is certainly good starting point. But the [ML process](http://machinelearningmastery.com/process-for-working-through-machine-learning-problems/) is a bit longer.

After we defined the problem, analyzed and prepared a dataset, we'd like to  train and evaluate our models using a few ML algorithms or deep architectures, and then iteratively tune them and possibly groups some models into an ensemble. On one hand we let the training process to find good parameters, on the other hand we're optimizing hyper-parameters like a kind of algorithm, deep architecture, learning rate, etc. Essentially we'd like to know what techniques work better. The overall goal is to build some really good model. All of this requires training a lot of models and comparing their results.

It requires the make a non-trivial number of experiments, sometimes similar to A/B testing.

It may be hard to keep the experiments out of chaos.

The first naive approach may be to hack everything on a single script/notebook, overwrite the code, get the data and just observe and maybe write down the results. Soon it becomes unmanageable, since we cannot reliably compare the results and reproduce the individual models.

Maybe we could commit each model along with it's results into Git, to preserve the history. Still it's hard to compare anything. Maybe we could copy the scripts and output data around. Still, we may once forget and overwrite our files without noticing.

We may start writing some helper scripts to identify every training run and store the results into separate directories, copy the model definition scripts around, etc. The same problem for every new task and dataset.

Now comes a lot of pain, since the lack of efficiency and reproducibility in comparing a lot of models hold us back from fast progress.

## MLaaS

We notice there exist a few services that manage the ML process for us:

- [Google Cloud ML](https://cloud.google.com/ml/)
- [Amazon ML](https://aws.amazon.com/machine-learning/)
- [Azure ML](https://azure.microsoft.com/en-us/services/machine-learning/)
- [BigML](https://bigml.com/)
- [YHat](https://www.yhat.com/)

The big cloud ML services usually make you pay for the model training time and predictions. Often deep learning on GPUs is not available, nor tools to manage the models and their results. Only BigML allows to manage the models and compare their results. However, it's limited only to their own decision trees. YHat is an option only for big companies, who can pay the big price.

## Existing projects

I tried searching also on [awesome-machine-learning](https://github.com/josephmisiti/awesome-machine-learning) for such a tool and found only one distantly relevant project:

- https://github.com/yandex/rep - reproducible training
- **[sacred](https://sacred.readthedocs.io/en/latest/)**
  - nice Python tool for organizing experiments, parameters, results and making them reproducible
  - it solves an important part of the problem

Still no tool to manage training of models and compare their results.

I tried to [ask on Reddit](https://www.reddit.com/r/MLQuestions/comments/5e508s/tool_to_manage_ml_model_data_and_metadata_for/), without any reply.

So it seems the only remaining solution is to write a tool myself.
