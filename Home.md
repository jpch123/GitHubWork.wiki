# 公众账号的功能的显示,删除和使用
用户注册了在新联系里显示公众账号的入口,用户使用使用移动通行证登录后才在新消息显示公众账号的入口,用户注销后删除两个入口.
只有在用户登录了移动通行证后,公众账号的两个入口才能使用,否则点击后弹出输入移动统一认证平台的密码框,因为使用公众账号平台需要token.

**新联系公众账号** 
* 添加公众账号到联系人列表中,在联系人listview里添加headerview,放置公众账号,使用headerview可以防止向全局的联系人中插入公众账号引起一系列的罗辑修改;
* 需要对listView的点击事件进行处理,区分点击的是否是公众账号;
* 新联系入口点击进入用户关注的公众账号列表,点击收藏的某个账号进入和公众账号回话的页面

**新消息公众账号**
* 用户登录后移动通信证后,如果公众账号里有消息在新消息列表里显示公众账号的入口,该入口如果有未读的消息显示红点,但不显示具体的数量,条目的time和Decs和是公众账号最新消息的时间和对应的decs
* 点击后进入公众账号消息列表,点击列表条目进入和公众账号回话的页面,

# 公众账号的消息类型
* 51;//单图文混排消息
* 52;//多图文混排消息
* 10;//文本消息
* 18;//表情消息
* 19;//位置信息
* 20;//纯图片消息
* 30;//纯视频消息
* 40;//纯音频消息
* 60;//短信

## 回话界面没有解析出来的消息类型有
* 18;//表情消息  **不确定表情消息指定是表情商店还是文本消息里的表情图片**
* 19;//位置信息  **后台应该还不支持**
* 60;//短信  **可能和文本消息一致**

## 文本消息里含有的表情图片不是融聊客户的的表情,需要单独的表情库
**没弄呢**

# 公众平台sdk
# sdk初始化

  `RcsPublicPlatformFactory.init(context, "UA token=\"" + localToken + "\"", phoneNum, sipUri, REALM);`
## 需要sdk 提供的接口
* 是否有未读消息,判断新消息列表里是否显示红点

  `public static boolean hasNotSeeMsg(){
		PublicListDAO dao = new PublicListDAO(App.getContext());
		boolean b = dao.isAllPa_uuid_HasNotSee(getGlobalVarUserID());
		return b;
	}`
* 获得公众账号最新消息,显示在新消息列表里的time 和decs

`PublicListDAO dao = new PublicListDAO(App.getContext());
		PublicListView bean = dao.getNewMessage(getGlobalVarUserID());`
* 获得某个公众账号的历史消息,进入回话页下拉刷新时请求数据库

`publicPlatformImpl.getPreMessage(pa_uuid, GlobalVar.userId,
				timestamp, 1, PAGE_SIZE, pageNum, false,true, mProgressHandler);`
* 获得某个公众账号某个时间点以后的消息,进入回话页时请求一次用以获得最新的消息

`new MsgUpdate(mActivity).UpdateAndSaveSpecifiedAccount(pa_uuid,new Handler())`
* 修改消息的阅读状态

`msgContentDAO.setMsgIsRead(userid, pa_uuid, msgid, sendStatus);`
* 删除消息 
 待给出删除的结果

`msgContentDAO.deleteUserOneSub(GlobalVar.userId, pa_uuid, msgid);`
* 获得账号的菜单

`ublicPlatformImpl.getPublicMenu(pa_uuid, timestamp, mHandler);`
* 单图文混排的view
* 多图文混排的view
* 公众账号头像
  待定
* 获得全部账号的消息
**待验证**

# 向公众账号发送消息
## 增加回话类型 
PublicAccount(4)
## 文本消息 
参照pm,增加了发送消息是的参数:回话类型是Single 还是PublicAccount的,在Message里区分公众账号的消息插入数据库,在MessageListener里区分消息公众账号的报告更新文本消息的发送状态

`public void run(MessageSession session) {
		NLog.i(TAG, "run");
		final MessageSession s = session;
		if(s != null){
			if(s.isReport){
				NLog.d(TAG, s.imdnId + ", " + s.toUri + ", " + s.sendStatus + ", " + s.reportType);
				if(s.chatType == ChatType.PublicAccount.value()){
					PublicAccountPlantformHelper.getInstance(mContext).notifiyMeSendMsgState(s);
				}else {
					ChatInfo c = new ChatInfo();
					c.setImdnId(s.imdnId);
					c.setMsgFrom(NgccTextUtils.toInternaltionalNumber(UserContext.current().getNumber()));
					c.setMsgTo(NgccTextUtils.dealPhoneNum(s.toUri));

					if(s.sendStatus == SendStates.Error.value()){
						c.setStatus(Status.falied);
					}
					else if (s.sendStatus == SendStates.OK.value()) {
						c.setStatus(Status.sent);
					}

					if(s.reportType == ReportType.Delivered.value()){
						c.setStatus(Status.received);
					}

					IUpdateMessage updateCallback = new IUpdateMessage() {
						@Override
						public void updateSuccess() {
							bindService(s);
						}
						@Override
						public void updateFailed() {
							NLog.e(TAG, "update receive report failed");
						}
					};
					c.setChatType(ChatInfo.ChatType.Single);

					// TODO: need to refact
					//Message.updateMsgStatus(c, updateCallback);
					BroadCast.updateStatus(c, updateCallback);
				}

			} else {
				NLog.i(TAG, "receive message");
				Message.insertChatInfo(s, new IInsertMessage() {
					
					@Override
					public void insertSuccess() {
						bindService(s);
					}
					
					@Override
					public void insertFailed() {
						NLog.e(TAG, "insert receive message report failed");
					}
					
					@Override
					public void hasSameMessage() {
						NLog.i(TAG, "receive same message");
					}
				});
			}
		} else {
			NLog.d(TAG, "message session is null");
		}
	}`







