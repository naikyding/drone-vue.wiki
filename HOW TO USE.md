## 操作

如果你要運行

- PULL DOCKER HUB IMAGE
  ```
  docker pull naikyding/drone-vue
  ```
- 運行專案
  這個 `container` 名稱為 `my-vue-app`，運行的 `image` 為 `naikyding/drone-ci`，將 `container` 內部的 `8081` 對接到本機的 `8080`。

  ```
  docker run -it -p 8080:8081 --name my-vue-app naikyding/drone-ci
  ```
