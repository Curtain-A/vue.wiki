elemntui-- form表单
1. 表单提交 form内只有一个输入框时,按回车会自动提交  第一次回车会刷新页面 ?
解决办法：
阻止form的默认事件。
即在form上加上这句话：@submit.native.prevent使用submit.ative.prevent