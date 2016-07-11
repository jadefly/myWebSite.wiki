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