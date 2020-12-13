=IM 设计=
== IM消息结构体 ==
===Protocal对象===
<pre>
{
"type":"",--由客户端发出 - 协议类型：发送通用数据（注意：此事件一定要与服务端protocal-type.js中定义的保持一致！
"from":"",  --“消息发送者uid”
"to":"",--消息接收者uid
"dataContent":dataContent  --要发送的数据内容
"fp":"", --20160921后启动uuid生成， uuid对象由uuid.js文件中代码定义，uuid生成可兼容IE7及以上浏览器（IE6未测试过）
"typeu":"", --应用层专用字段——用于应用层存放聊天、推送等场景下的消息类型。注意：此值为-1时表示未定义。MobileIMSDK_Web框架中，本字段为保留字段，不参与框架的核心算法，专留用应用层自行定义和使用。
"msgTime":""  --消息的发出时间，本字段目前用于聊天消息记录时，可为空
}=
</pre>


===消息内容对象===
<pre>
{
"msgType":"", -- '消息类型（1-单聊消息，2-群聊消息，3-群公告，4-系统消息，5-系统指令）',
"contentType":"",--内容类型（1-文本，2-图文，3音频，4-视频，5-外链）
"msgContent":"", --'内容',
"sendToGroup":"",--分组id
"sendBy":"",  --消息发送者id
"sendToUser":""  --消息接收者id
}
</pre>

===系统指令===
<pre>
  const SYS_INSTRUCT_NOSPEAK = "1";	//禁言
  const SYS_INSTRUCT_SPEAK = "2";		//允许发言
  const SYS_INSTRUCT_FORCELEFT = "3";	//强制退出
  const SYS_INSTRUCT_NOCHAT = "4";	//禁止聊天
  const SYS_INSTRUCT_CHAT = "5";		//允许聊天
  const SYS_INSTRUCT_USER_ONLONE = "6";		//用户上线
  const SYS_INSTRUCT_USER_OFFLONE = "7";		//用户离线
  const SYS_INSTRUCT_ALL_USER_MUTE = "8";		//全员静音
  const SYS_INSTRUCT_ALL_USER_SPEAK = "9";		//全员语音
  const SYS_INSTRUCT_RAISE_HANDS = "10";		//举手
</pre>

===恢复聊天===
<pre>
{
"dataContent":{"msgType":"5","contentType":"1","msgContent":"5","sendToGroup":"13","sendBy":"ff80808164d0400b0164d06cf39c003b","sendToUser":"0"},
"fp":"e9451620-93db-11e8-ada1-fb949e59e0d6", --20160921后启动uuid生成， uuid对象由uuid.js文件中代码定义，uuid生成可兼容IE7及以上浏览器（IE6未测试过）
"type":"2",--由客户端发出 - 协议类型：发送通用数据（注意：此事件一定要与服务端protocal-type.js中定义的保持一致！
"from":"ff80808164d0400b0164d06cf39c003b",  --“消息发送者uid”
"to":"0",--消息接收者uid
"typeu":"-1", --应用层专用字段——用于应用层存放聊天、推送等场景下的消息类型。注意：此值为-1时表示未定义。MobileIMSDK_Web框架中，本字段为保留字段，不参与框架的核心算法，专留用应用层自行定义和使用。
"msgTime":null  --消息的发出时间，本字段目前用于聊天消息记录时，可为空
}
</pre>
===禁止聊天===
<pre>
{
"dataContent":{"msgType":"5","contentType":"1","msgContent":"4","sendToGroup":"13","sendBy":"ff80808164d0400b0164d06cf39c003b","sendToUser":"0"},
"fp":"5996e380-93d8-11e8-ada1-fb949e59e0d6", --20160921后启动uuid生成， uuid对象由uuid.js文件中代码定义，uuid生成可兼容IE7及以上浏览器（IE6未测试过）
"type":"2",--由客户端发出 - 协议类型：发送通用数据（注意：此事件一定要与服务端protocal-type.js中定义的保持一致！
"from":"ff80808164d0400b0164d06cf39c003b",  --“消息发送者uid”
"to":"0",--消息接收者uid
"typeu":"-1", --应用层专用字段——用于应用层存放聊天、推送等场景下的消息类型。注意：此值为-1时表示未定义。MobileIMSDK_Web框架中，本字段为保留字段，不参与框架的核心算法，专留用应用层自行定义和使用。
"msgTime":null  --消息的发出时间，本字段目前用于聊天消息记录时，可为空
}
</pre>
===全员静音===
<pre>
{
"dataContent":{
"msgType":"5", -- '消息类型（1-单聊消息，2-群聊消息，3-群公告，4-系统消息，5-系统指令）',
"contentType":"1",--内容类型（1-文本，2-图文，3音频，4-视频，5-外链）
"msgContent":"2", --'内容',
"sendToGroup":"13",--分组id
"sendBy":"ff80808164d0400b0164d06cf39c003b",  --消息发送者id
"sendToUser":"0"  --消息接收者id
},
"fp":"0aa5cd50-93d7-11e8-ada1-fb949e59e0d6", --20160921后启动uuid生成， uuid对象由uuid.js文件中代码定义，uuid生成可兼容IE7及以上浏览器（IE6未测试过）
"type":"2",--由客户端发出 - 协议类型：发送通用数据（注意：此事件一定要与服务端protocal-type.js中定义的保持一致！
"from":"ff80808164d0400b0164d06cf39c003b",  --“消息发送者uid”
"to":"0",--消息接收者uid
"typeu":"-1", --应用层专用字段——用于应用层存放聊天、推送等场景下的消息类型。注意：此值为-1时表示未定义。MobileIMSDK_Web框架中，本字段为保留字段，不参与框架的核心算法，专留用应用层自行定义和使用。
"msgTime":null  --消息的发出时间，本字段目前用于聊天消息记录时，可为空
}
</pre>

===全员语音示例===
<pre>
{
"dataContent":{
"msgType":"5", -- '消息类型（1-单聊消息，2-群聊消息，3-群公告，4-系统消息，5-系统指令）',
"contentType":"1",--内容类型（1-文本，2-图文，3音频，4-视频，5-外链）
"msgContent":"1", --'内容',
"sendToGroup":"13",--分组id
"sendBy":"ff80808164d0400b0164d06cf39c003b",  --消息发送者id
"sendToUser":"0"  --消息接收者id
},
"fp":"5996e380-93d8-11e8-ada1-fb949e59e0d6", --20160921后启动uuid生成， uuid对象由uuid.js文件中代码定义，uuid生成可兼容IE7及以上浏览器（IE6未测试过）
"type":"2",--由客户端发出 - 协议类型：发送通用数据（注意：此事件一定要与服务端protocal-type.js中定义的保持一致！
"from":"ff80808164d0400b0164d06cf39c003b",  --“消息发送者uid”
"to":"0",--消息接收者uid
"typeu":"-1", --应用层专用字段——用于应用层存放聊天、推送等场景下的消息类型。注意：此值为-1时表示未定义。MobileIMSDK_Web框架中，本字段为保留字段，不参与框架的核心算法，专留用应用层自行定义和使用。
"msgTime":null  --消息的发出时间，本字段目前用于聊天消息记录时，可为空
}
</pre>