
## Useful PR Filters

### PRs for those who want to help

* [Low Complexity PRs needing attention](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Arequired+label%3A%22review+complexity+%3A+low%22+)
    - Trivial changes to code that most beginner devs (or those who want a break) can tackle. e.g. UI fix
* [Medium Complexity PRs needing attention](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Arequired+label%3A%22review+complexity+%3A+medium%22 )
    - Generally require more time to grok but manageable by beginner to medium expertise level
* [High Complexity PRs needing attention](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Arequired+label%3A%22review+complexity+%3A+high%22)
    - Generally require indepth knowledge of LLMs or GPUs


### PRs for those who want to merge

* [Merging Soon, Already Approved and CI Passed](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved+status%3Asuccess+label%3A%22merging+soon%22)
    - Useful to find any PRs overloooked and is already slated to be included very soon

* [Merging Soon, Already Approved](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved+label%3A%22merging+soon%22)
    - Useful to find any PRs that is about to be merged but may be falling behind in CI

* [Approved And CI Passed](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved+status%3Asuccess)
    - Useful to find any PRs that is already approved and may be suitable for final check before either merging immediately or add a merging soon label

* [Approved And CI Not Passed](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+review%3Aapproved+status%3Afailure)
    - Useful to find any PRs that is already approved and but needs focused CI fixes to get back on track


* [Not Reviewed But CI Passed And Recently Updated](https://github.com/ggerganov/llama.cpp/pulls?q=is%3Apr+is%3Aopen+status%3Asuccess+review%3Arequired+sort%3Aupdated-desc)
    - Useful to find any PRs that has not yet been reviewed, but is actively being worked on and has passing CI checks

#### Using CI Status Filters

* `status:success` Only pull requests with all successful statuses
* `status:failure` Only pull requests that have statuses in the failure or error state
* `status:pending` Only pull requests with no statuses or at least one status in the pending state

https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests#search-by-commit-status