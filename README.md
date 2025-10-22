# BSD-3-Clause
CRITERIA_CLF = {     "gini": _criterion.Gini,     "log_loss": _criterion.Entropy,     "entropy": _criterion.Entropy, } CRITERIA_REG = {     "squared_error": _criterion.MSE,     "friedman_mse": _criterion.FriedmanMSE,     "absolute_error": _criterion.MAE,     "poisson": _criterion.Poisson, }
