## 제목
여기는 Markdown을 위한 본문입니다.

* 리스트 1
* 리스트 2


```
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>XML 파일을 GET 방식으로 로드하기</title>
<style>
td {
	boarder: 1px solid gray;
}
</style>
<script src="../include/jquery-3.2.1.min.js"></script>
<script>
$(function() {
	$.get("item.xml", function(data){
		$("#treeData").append(
			"<tr><td>id</td>" + "<td>name</td>"
			+"<td>price</td>" + "<td>description</td>" + "</tr>");
		$(data).find("item").each(function(i) {
			var $item = $(this);
			$("#treeData").append("<tr>" + "<td>"
				+ $item.attr("id") + "</td>"+ "<td>"
				+ $item.attr("name") + "</td>" + "<td align='right'>"
				+ $item.find("price").text() + "</td>" + "<td>"
				+ $item.find("description").text() + "</td>" + "</tr>");
		});
	});
});
</script>
</head>

<body>
<table id="treeData"></table>
</body>
</html>

```

