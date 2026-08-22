## About me

TODO: add a short description of who you are and where you are from.

## Project overview

TODO: add a description of the project goals and technical approach.

## Project recap

TODO: add a summary of what you did.

### Completed work

The work required to develop all four algorithms involved several layers of implementation and supporting changes. These can broadly be categorized into:

- [Utility packages](#utility-packages)
- [Loss function gradients](#loss-function-gradients)
- [Other dependencies](#other-dependencies)
- [Maintenance work](#maintenance-work)

More specifically:

#### Utility packages
- [feat: add `ml/base/sgd/params/*`](https://github.com/stdlib-js/stdlib/pull/13968)
- [feat: add `ml/base/sgd/params/struct-factory`](https://github.com/stdlib-js/stdlib/pull/13875)
- [feat: add `ml/base/sgd-classification/penalty-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13670)
- [feat: add `ml/base/sgd-classification/penalty-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13669)
- [feat: add utilities for resolving penalty enumeration constants](https://github.com/stdlib-js/stdlib/pull/13636)
- [feat: add `ml/base/sgd-classification/penalties`](https://github.com/stdlib-js/stdlib/pull/13623)
- [feat: add `ml/base/sgd-classification/learning-rate-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13475)
- [feat: add `ml/base/sgd-classification/learning-rate-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13474)
- [feat: add `ml/base/sgd-classification/loss-function-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13473)
- [feat: add `ml/base/sgd-classification/loss-function-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13471)
- [feat: add utilities for resolving loss function enumeration constants](https://github.com/stdlib-js/stdlib/pull/13430)
- [feat: add utilities for resolving learning rate enumeration constants](https://github.com/stdlib-js/stdlib/pull/13429)
- [feat: add `ml/base/sgd-classification/learning-rates`](https://github.com/stdlib-js/stdlib/pull/13377)
- [feat: add `ml/base/sgd-classification/loss-functions`](https://github.com/stdlib-js/stdlib/pull/13333)
- [feat: add `ml/strided/dkmeans-distance`](https://github.com/stdlib-js/stdlib/pull/13062)
- [feat: add `ml/base/kmeans/results/struct-factory`](https://github.com/stdlib-js/stdlib/pull/12356)
- [feat: add `ml/base/kmeans/metric-resolve-str`](https://github.com/stdlib-js/stdlib/pull/12322)
- [feat: add `ml/base/kmeans/metric-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/12321)
- [feat: add `ml/base/kmeans/algorithm-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/12129)
- [feat: add `ml/base/kmeans/algorithm-resolve-str`](https://github.com/stdlib-js/stdlib/pull/12128)
- [feat: add `ml/base/kmeans/algorithm-str2enum and ml/base/kmeans/algorithm-enum2str`](https://github.com/stdlib-js/stdlib/pull/12119)

#### Loss function gradients
- [feat: add `ml/base/loss/float64/huber-gradient`](https://github.com/stdlib-js/stdlib/pull/13521)
- [feat: add `ml/base/loss/float64/squared-epsilon-insensitive-gradient`](https://github.com/stdlib-js/stdlib/pull/13498)
- [feat: add `ml/base/loss/float64/squared-error-gradient`](https://github.com/stdlib-js/stdlib/pull/13363)
- [feat: add `ml/base/loss/float64/epsilon-insensitive-gradient`](https://github.com/stdlib-js/stdlib/pull/13249)
- [feat: add `ml/base/loss/float64/squared-hinge-gradient`](https://github.com/stdlib-js/stdlib/pull/13192)
- [feat: add `ml/base/loss/float64/modified-huber-gradient`](https://github.com/stdlib-js/stdlib/pull/13139)
- [feat: add `ml/base/loss/float64/log-gradient`](https://github.com/stdlib-js/stdlib/pull/12241)
- [feat: add `ml/base/loss/float64/hinge-gradient`](https://github.com/stdlib-js/stdlib/pull/12216)

#### Other dependencies
- [feat: add `number/int64/base/assert/is-equal`](https://github.com/stdlib-js/stdlib/pull/14093)
- [feat: add `number/int64/base/to-words`](https://github.com/stdlib-js/stdlib/pull/14092)
- [feat: add `number/int64/base/identity`](https://github.com/stdlib-js/stdlib/pull/13831)
- [feat: add `number/int64/base/get-high-word`](https://github.com/stdlib-js/stdlib/pull/13815)
- [feat: add `number/int64/base/get-low-word`](https://github.com/stdlib-js/stdlib/pull/13814)
- [bench: refactor C benchmarks to use pre-computed values](https://github.com/stdlib-js/stdlib/pull/13798)
- [feat: add `stats/strided/distances/dcorrelation`](https://github.com/stdlib-js/stdlib/pull/11917)
- [feat: add `stats/strided/dpcorr`](https://github.com/stdlib-js/stdlib/pull/11818)

#### Maintenance work
- [feat!: migrate `ml/base/sgd-classification` to `ml/base/sgd`](https://github.com/stdlib-js/stdlib/pull/13712)
- [feat: add support for none to indicate no regularization](https://github.com/stdlib-js/stdlib/pull/13672)
- [fix: rename enum to match conventions](https://github.com/stdlib-js/stdlib/pull/13378)
- [fix: add suffix wrappers and replace inline NaN literal](https://github.com/stdlib-js/stdlib/pull/11947)
- [bench: fix benchmark input in `stats/strided/dpcorrwd`](https://github.com/stdlib-js/stdlib/pull/11918)

### Current state

TODO: add a summary of the current state of the project.

### What remains

TODO: add a summary of what remains left to do. If there is a tracking issue, include a link to that issue.

## Challenges and lessons learned

TODO: add a summary of any unexpected challenges that you faced, along with any lessons learned during the course of your project.

## Conclusion

TODO: add a report summary and include any acknowledgments (e.g., shout outs to contributors/maintainers who helped out along the way, etc).
