```
kubectl get node ## 노드 검색

kubectl drain <nodename> ## 해당 노드에 pod를 배치할수 없게 예약
```
kubectl drain worknode2 사용했을때
![](https://user-images.githubusercontent.com/34677049/75405111-f7a07d00-594f-11ea-99b1-67b50097faeb.PNG)

사용후 노드 2번에있던 pod가 노드 1번으로 이동
![](https://user-images.githubusercontent.com/34677049/75405116-fcfdc780-594f-11ea-93de-4bd9ad1bdf5d.PNG)   

![](https://user-images.githubusercontent.com/34677049/75405119-fff8b800-594f-11ea-92af-04c6cea0f05b.PNG)
