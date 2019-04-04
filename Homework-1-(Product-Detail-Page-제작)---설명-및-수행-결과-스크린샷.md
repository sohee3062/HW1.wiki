한성대학교 컴퓨터공학부<br>
1692155 한소희<br>
웹프레임워크2 HW1<br><br>

* **detail page 추가 부분 설명**<br><br>
제품 목록 조회 페이지인 product.jsp에서 표 오른쪽에 클릭시 상세설명 페이지로 가는 아이콘을 추가하였습니다.<br>
제품 항목의 상세페이지 아이콘을 클릭하면 url이 "/viewProduct/${product.id}"로, 선택한 제품의 id(product.id)와 함께 controller에 넘어갑니다. controller에서는 이 url로 매핑한 viewProduct함수가 호출됩니다.<br>
controller의 viewProduct함수에서 service를 호출하여 받아온 id로 Product객체를 받아와서 Model에 저장을 합니다.<br>
마지막으로 viewProduct.jsp에 Model(Product 포함)을 전달합니다.<br>
viewProduct.jsp에서는 Model을 통해 전달된 Product객체를 "product.변수이름"으로 조회하여 원하는 정보를 표시합니다.<br>
제품의 이미지는 제품의 이름(product.name)과 같게 저장을하여 "/resources/images/${product.name}.jpg"로 이미지 경로를 얻어옵니다.<br><br>

* **전체 수행 결과**<br><br>
**1. admin 계정(ADMIN 권한)으로 로그인 한 경우**<br>
결과 : ADMIN권한이기 때문에 페이지의 메뉴 바에 AdminPage 항목이 보여지고 productInventory페이지에서 제품을 삭제/수정 가능합니다.<br><br>
URL : http://localhost:8080/HW1/login<br>
![image](https://user-images.githubusercontent.com/44288427/55541224-820c3c80-56ff-11e9-8029-44a5c5a05f57.png)<br>
URL : http://localhost:8080/HW1/admin<br>
![image](https://user-images.githubusercontent.com/44288427/55540725-86842580-56fe-11e9-9464-7557e625bc61.png)<br>
URL : http://localhost:8080/HW1/productInventory<br>
![image](https://user-images.githubusercontent.com/44288427/55540733-884de900-56fe-11e9-9698-fd886bc92282.png)<br>
URL : http://localhost:8080/HW1/productInventory/updateProduct/1<br>
![image](https://user-images.githubusercontent.com/44288427/55540917-e1b61800-56fe-11e9-9d4c-af6e1e215b6a.png)<br><br><br>
**2. shhan계정(USER 권한)으로 로그인 한 경우**<br>
결과 : USER권한이므로 페이지의 메뉴 바에 AdminPage 항목이 보이지않습니다.<br><br>
URL : http://localhost:8080/HW1/login<br>
![image](https://user-images.githubusercontent.com/44288427/55541619-4aea5b00-5700-11e9-8b13-db5380b1848a.png)<br>
URL : http://localhost:8080/HW1/<br>
![image](https://user-images.githubusercontent.com/44288427/55541646-58074a00-5700-11e9-920d-a883df3366d1.png)<br><br><br>
**3. 성공적으로 로그아웃을 한 경우**<br>
결과 : 로그인 페이지로 넘어가고 파란색 글씨로 로그아웃을 성공적으로 했다는 문구가 뜹니다.<br><br>
URL : http://localhost:8080/HW1/login?logout<br>
![image](https://user-images.githubusercontent.com/44288427/55541823-bd5b3b00-5700-11e9-8d0a-709f5fb534bd.png)<br><br><br>
**4. 제품 목록 조회 페이지로 이동한 경우**<br>
결과 : 제품 목록이 표로 조회가 됩니다. 표의 맨 오른쪽에 제품 목록 상세페이지로 이동할 수 있는 버튼이 추가되었습니다.<br><br>
URL : http://localhost:8080/HW1/products<br>
![1](https://user-images.githubusercontent.com/44288427/55536029-bbd74600-56f3-11e9-9d3b-488e4cc6c779.png)<br><br><br>
**5. 각 항목의 제품 상세보기 버튼을 클릭한 경우**<br>
결과 : 제품의 id값이 Controller(ProductContoller)로 전달되어 해당 제품 정보를 받아와 View(viewProduct.jsp)에 표시가 됩니다<br><br>
URL : http://localhost:8080/HW1/viewProduct/1<br>
![2](https://user-images.githubusercontent.com/44288427/55536625-348ad200-56f5-11e9-804f-bb26474e1e2e.png)<br>
URL : http://localhost:8080/HW1/viewProduct/2<br>
![3](https://user-images.githubusercontent.com/44288427/55536626-348ad200-56f5-11e9-9626-ab6ae44340a6.png)<br>
URL : http://localhost:8080/HW1/viewProduct/3<br>
![4](https://user-images.githubusercontent.com/44288427/55536627-35236880-56f5-11e9-95cf-207a6df71e5a.png)<br>
URL : http://localhost:8080/HW1/viewProduct/7<br>
![5](https://user-images.githubusercontent.com/44288427/55536628-35236880-56f5-11e9-89f3-d77930ecd963.png)<br>
URL : http://localhost:8080/HW1/viewProduct/9<br>
![6](https://user-images.githubusercontent.com/44288427/55536623-348ad200-56f5-11e9-9a2d-102824961751.png)<br>



