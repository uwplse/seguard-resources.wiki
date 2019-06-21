```
    IMPLICIT_DATAFLOW_ALL   = False
    ONE_COMPONENT_AT_A_TIME = False
    NO_EXCEPTIONAL          = True
    NO_CALLBACKS            = False

    feature_opts = []

    if IMPLICIT_DATAFLOW_ALL:
        feature_opts.extend(["-i", "ALL"])
    if ONE_COMPONENT_AT_A_TIME:
        feature_opts.append("-ot")
    if NO_EXCEPTIONAL:
        feature_opts.append("-ne")
    if NO_CALLBACKS:
        feature_opts.append("-nc")
```