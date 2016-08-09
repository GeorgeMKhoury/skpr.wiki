Welcome to the skpr wiki!
Some features on the roadmap:

* returning effect power from the monte carlo simulations

* returning the parameter estimates from monte carlo simulations

* update the API for splitplot designs, so the user doesn't have to do as much mental math. You will only have to specify the # of blocks, total runs

* change API for eval_design_mc to specialize in GLMs. You won't have to provide random generating functions, just the name of your GLM family. This will require some code refactoring, but that is necessary because I don't think we handle block noise properly for GLMs apart from linear models.