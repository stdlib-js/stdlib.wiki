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
Packages used to implement the parameters object required by the SGD trainer kernel:
- [feat: add `ml/base/sgd/params/*`](https://github.com/stdlib-js/stdlib/pull/13968)
- [feat: add `ml/base/sgd/params/struct-factory`](https://github.com/stdlib-js/stdlib/pull/13875)

Packages used to implement the `penalty` enum for the SGD package:
- [feat: add `ml/base/sgd-classification/penalty-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13670) (later migrated to `ml/base/sgd/penalty-resolve-enum`)
- [feat: add `ml/base/sgd-classification/penalty-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13669) (later migrated to `ml/base/sgd/penalty-resolve-str`)
- [feat: add utilities for resolving penalty enumeration constants](https://github.com/stdlib-js/stdlib/pull/13636)
- [feat: add `ml/base/sgd-classification/penalties`](https://github.com/stdlib-js/stdlib/pull/13623) (later migrated to `ml/base/sgd/penalties)

Packages used to implement the `learning rate` enum for the SGD package:
- [feat: add `ml/base/sgd-classification/learning-rate-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13475) (later migrated to` `ml/base/sgd/learning-rate-resolve-str`)
- [feat: add `ml/base/sgd-classification/learning-rate-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13474) (later migrated to `ml/base/sgd/learning-rate-resolve-enum`)
- [feat: add utilities for resolving learning rate enumeration constants](https://github.com/stdlib-js/stdlib/pull/13429)
- [feat: add `ml/base/sgd-classification/learning-rates`](https://github.com/stdlib-js/stdlib/pull/13377) (later migrated to `ml/base/sgd/learning-rates`)

Packages used to implement the `loss function` enum for the SGD package:
- [feat: add `ml/base/sgd-classification/loss-function-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/13473) (later migrated to `ml/base/sgd/loss-function-resolve-enum`)
- [feat: add `ml/base/sgd-classification/loss-function-resolve-str`](https://github.com/stdlib-js/stdlib/pull/13471) (later migrated to `ml/base/sgd/loss-function-resolve-str`)
- [feat: add utilities for resolving loss function enumeration constants](https://github.com/stdlib-js/stdlib/pull/13430)
- [feat: add `ml/base/sgd-classification/loss-functions`](https://github.com/stdlib-js/stdlib/pull/13333) (later migrated to `ml/base/sgd/loss-functions`)

Package used to store K-Means results:
- [feat: add `ml/base/kmeans/results/struct-factory`](https://github.com/stdlib-js/stdlib/pull/12356)

Package used to calculate the distance between two strided arrays based on a specified metric:
- [feat: add `ml/strided/dkmeans-distance`](https://github.com/stdlib-js/stdlib/pull/13062)

Packages used to implement the `metric` enum for the K-Means package:
- [feat: add `ml/base/kmeans/metric-resolve-str`](https://github.com/stdlib-js/stdlib/pull/12322)
- [feat: add `ml/base/kmeans/metric-resolve-enum`](https://github.com/stdlib-js/stdlib/pull/12321)

Packages used to implement the `algorithm` enum for the K-Means package:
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

- Almost all low-level kernels and utility packages required for the four algorithms have been implemented or are currently awaiting review.
- Pull requests have been raised for nearly all the required strided kernels and are ready for review.
- Implementing the high-level, user-facing APIs for all four algorithms would bring the project to completion.

Pull requests currently under review:
- [feat: add `array/int64`](https://github.com/stdlib-js/stdlib/pull/14188)
- [feat: add `ml/base/sgd/assert/is-regression-loss-function`](https://github.com/stdlib-js/stdlib/pull/13879)
- [feat: add `ml/base/sgd/assert/is-classification-loss-function`](https://github.com/stdlib-js/stdlib/pull/13877)
- [refactor: rename sqeuclidean to squared-euclidean](https://github.com/stdlib-js/stdlib/pull/13628)
- [feat: add `ml/strided/dsgd-trainer`](https://github.com/stdlib-js/stdlib/pull/13614)
- [feat: add `ml/strided/dkmeans-compute-inertia`](https://github.com/stdlib-js/stdlib/pull/13004)
- [feat: add `ml/strided/dkmeans-closest-centroids`](https://github.com/stdlib-js/stdlib/pull/12953)
- [feat: add `ml/base/kmeans/stats/struct-factory`](https://github.com/stdlib-js/stdlib/pull/12856)
- [feat: add `ml/strided/dkmeans-init-random-partition`](https://github.com/stdlib-js/stdlib/pull/12819)
- [feat: add `ml/base/kmeans/results/*`](https://github.com/stdlib-js/stdlib/pull/12429)
- [feat: add `ml/strided/dkmeans-init-plus-plus`](https://github.com/stdlib-js/stdlib/pull/12312)
- [feat: add `ml/base/loss/float64/hinge`](https://github.com/stdlib-js/stdlib/pull/11953)

### What remains

The high-level, user-facing APIs for all four algorithms are still remaining, along with the loss function implementations and a few utility packages required by the strided kernels.

This [tracking issue](https://github.com/stdlib-js/stdlib/issues/12875) provides a complete overview of the packages, including those that have already been implemented and those that are still pending.

Machine learning is a vast and continuously evolving field, with no shortage of algorithms to implement. I hope to have the opportunity to continue contributing to stdlib and expand its machine learning capabilities with more algorithms in the future.

## Challenges and lessons learned

This Google Summer of Code cohort with stdlib has been a valuable learning experience. From working through unexpected blockers to learning new conventions and approaches, each challenge provided an opportunity to improve my understanding of both the codebase and the development process. Some of the key challenges I encountered and the lessons I learned are outlined below.

- **State management of PRNGs with N-API bindings**: This was one of the biggest blockers I encountered and initially made me question whether implementing K-Means as a C addon would be feasible. After discussing the problem with my mentor, [Athan](https://github.com/kgryte), during our weekly 1:1 meetings, we were able to work towards a solution. This experience taught me the importance of discussing difficult problems early and exploring the constraints of the underlying system rather than abandoning an approach prematurely. I hope to continue working on and refining this solution beyond GSoC'26.

- **Handling optional parameters**: The strided SGD kernel accepts several optional parameters. While JavaScript naturally supports optional parameters, C does not provide an equivalent mechanism, and we also needed to keep the JavaScript and C APIs consistent. This made parameter handling particularly challenging. [Athan](https://github.com/kgryte) introduced me to a clean approach using parameterized arrays. The arrays can vary in size depending on the options selected by the user, while the kernel accesses the parameters using a predefined ordering. This was a useful lesson in designing interfaces that bridge languages with different programming models.

- **Using debug logs effectively**: Unlike many mathematical and statistical routines, machine learning algorithms typically involve iterative computations that can run for a significant amount of time. When something goes wrong, it can therefore be difficult to determine where the issue occurred. I learned the importance of providing useful debug information at different stages of execution so that users and developers can understand the progress and behavior of an algorithm. For this, we used the debug library to provide structured debug output without cluttering the normal output of the package.

## Conclusion

Overall, I had a great summer working with stdlib and I am incredibly grateful for the opportunity to be part of this community. This experience would not have been possible without the constant guidance and support of my project mentors, [Athan](https://github.com/kgryte) and [Philipp Burckhardt](https://github.com/Planeshifter). Their feedback, discussions, and willingness to help me work through difficult problems played a major role in my growth throughout the cohort.

Over the course of GSoC, I have grown not only as a developer but also as a contributor to a large, actively maintained open-source project. This was my first experience contributing extensively to a codebase that is used by developers and projects around the world. Knowing that the code I wrote could eventually become part of someone else's project is both exciting and deeply rewarding.

I would also like to thank [Mara](https://github.com/batpigandme), [Gunj](https://github.com/gunjjoshi), and [Karan](https://github.com/anandkaranubc) for their support throughout the cohort, as well as my fellow GSoC contributors [Prajjwal](https://github.com/prajjwalbajpai), [Pratik](https://github.com/iampratik13), [Kaustubh](https://github.com/MeKaustubh07), and [Sachin](https://github.com/Sachinn-64) for the discussions, collaboration, and shared experiences along the way. The community around stdlib made the entire experience much more enjoyable.

Although the GSoC cohort is coming to an end, my work with stdlib does not end here. I have many ideas for expanding its machine learning capabilities, and I hope to continue contributing new algorithms, utilities, and improvements to the project. There is still a lot to explore, and I am excited to keep learning and contributing.

This may be the end of my GSoC journey, but it is only the beginning of my journey with stdlib. I am looking forward to what comes next!