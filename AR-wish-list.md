


# AR wish list app


##### **1.  유저시나리오**

![](https://github.com/minb234/CapStoneDesign/blob/master/AR%20wish%20list(%EC%9C%A0%EC%A0%80%20%EC%8B%9C%EB%82%98%EB%A6%AC%EC%98%A4).PNG?raw=true)

##### **2.  타겟설정**


>옷, 신발, 인테리어 소품(화분, 조명)을 타겟을 설정하고 각각의 카테고리마다 3가지씩 제품을 설정하고 그 중 마음에 드는 제품을 wishlist에 담을 수 있게 설정한다.
제품은 3d max를 이용해 모델링 할 예정입니다.

옷 : [제품선택]![](https://evermotion.org/files/model_images/7465b32c7290faf70692bfe6364325ff.jpg)
     [제품전시]![](https://img-new.cgtrader.com/items/649540/90ab771d06/clothing-set2-3d-model-max-obj-fbx-mtl.jpg)

신발 : [제품선택]![](https://d2t1xqejof9utc.cloudfront.net/screenshots/pics/f74c4184f18f6483dd3367737a582eda/large.jpg)
       [제품전시]![](http://image2.daisomall.co.kr/data/daiso_data/images/product/00/01/13/77/70/b_0001137770.gif)

모자 : [제품선택]]![](https://media.sketchfab.com/urls/6f804f9373144dca971f32c97e228ef0/dist/thumbnails/621e69e25f154232b3b44d6cd4e5da71/1024x576.jpeg)
       [제품전시]![](https://png.pngtree.com/element_origin_min_pic/16/10/10/1757fb5c90c726a.jpg)

인테리어 소품 
 - 화분 :
  [제품선택] ![](https://image.shutterstock.com/z/stock-vector-isometric-sanseveria-and-flowerpot-indoor-office-and-house-plant-interior-decoration-element-d-474542236.jpg)
   [제품전시]![](https://pbs.twimg.com/media/DkStIvrU4AAsYqU.jpg)

 - 조명 : 조명은 주변의 밝기를 어둡게 한 뒤 제품을 보여준다.
   [제품선택]![](http://img.wemep.co.kr/deal/5/560/3655605/ea73a99ff7e3069af24945391b91232d03c25202.jpg)
   [제품전시] ![](https://pbs.twimg.com/media/CxZicu5UAAAi2IP.jpg)

이와 같이 제품 선택 시에는 제품을 한 제품씩만 보여줄 것이고 제품 전시에는 내가 고른 제품들을 한눈에 볼 수 있도록 할 예정입니다. 
옷과 신발 같은 경우는 흰,검,빨,파 색을 선택 할 수 있도록 해준다.



##### **3.  기술적인 관점**


>ARCORE의 Agumented Image를 이용해서 특정 이미지(옷,신발,인테리어소품을 상징하는 이미지)를 마커로 설정하여 해당하는 AR오브젝트를 마커  위에 생성시킨다.

 
옷, 신발 : 마커위에 AR 오브젝트를 생성하여 해당 제품의 전체전인 모습을 확인할 수 있다. 
> https://www.youtube.com/watch?v=6p2qWnk5HyM
https://www.youtube.com/watch?v=WjN3CSXF9x0

 
 인테리어 소품 : ARcore의 기능인 평면을 인식하여 AR오브젝트를 생성하여
 원하는 위치에 소품을 생성하고 인테리어 소품을 주변 환경과 어울리는지 
 크기와 배치를  실제 구매하지 않더라도 확인할 수 있다.
>https://www.youtube.com/watch?v=vDNzTasuYEw