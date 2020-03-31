# Testing

## Unit testing

Scripts embedded within this pipeline can be tested with `pytest`. Go within the tests sub-directory and run:

```{sh}
make all-unit-tests
```

## Pipeline testing

The smoke tests are used for continuous integration, just go within the tests sub-directory and run:

```{sh}
make test-conda-report.html         # To test pipeline
make test-singularity-report.html   # To test pipeline within singularity
```

## CI

Continuous integration is available. See the "Actions" tab on Github.
