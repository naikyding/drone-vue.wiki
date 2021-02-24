# vue x drone x docker

此專案為 `vue cli` 建構的工程，使用 `drone` 來做自動化流程

## 流程

- 開發
- push feature/\* brance
- feature/\* -> develop (發 pr)
- (auto) Drone -> run unit test [Pedding]
- (auto) Drone -> unit test [Verified]
- 同意合拼
- develop -> master (發 pr)
- (auto) Drone -> docker [Pedding]
  - build
  - push docker hub
