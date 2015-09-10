#####实例化队列 new Queue(runMax, *con*) 
- runMax 并行运行队列方法的最大个数
- con 配置队列 **开始 结束** 事件,运行单元的 **成功,失败** 事件及配置执行单元出错的 **重试** 机制。  
```javascript
var queue = new queue-fun.Queue()(100,{
		"event_succ":function(){}    //成功
		,"event_err":function(){}    //失败
		,"event_begin":function(){}  //队列开始
		,"event_end":function(){}    //队列完成
		,"event_add":function(){}    //有执行项添加进执行单元后执行,注意go及jump不会触发  
		,"retryON":0                 //队列单元出错重试次数  
		,"retryType":0               //重试模式true/false(优先/搁置)执行
		,"timeout":0                 //<=0无超时 超时后以'timeout'为理由拒绝
	})`
```