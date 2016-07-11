<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>无标题文档</title>
<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=no" />
<script type="text/javascript">
	/*根据clientWidth自动调整html结点的font-size*/
	var cssEl=document.createElement('style');
	document.documentElement.firstElementChild.appendChild(cssEl);
	function setPxPerRem(){
		var dpr=1;
		var pxPerRem=document.documentElement.clientWidth*dpr/16;
		cssEl.innerHTML='html{font-size:'+pxPerRem+'px !important}';
	}
	setPxPerRem();
</script>
</head>

<body>
你好！
</body>
</html>

