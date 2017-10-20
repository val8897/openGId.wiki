**1/2. app.js 获取转发信息**
```javascript
globalData:{
	shareTicket: null
},
onShow: function(res){
	console.log('App onShow',res)
	if(res.shareTicket){
		let that = this
		wx.getShareInfo({
			shareTicket: res.shareTicket,
			success(res) {
				console.log(16,res,res.encryptedData,res.iv)
				//从群聊打开，拿到转发带来的shareTicket信息，page页面使用再请求后端接口解密openGId
				getApp().globalData.shareTicket = res
			},
			fail(res){
				console.log(23,res)
			}
		})
	}
},
```

**page页面设置转发信息**
```javascript
onShow: function () {
	//开启转发，app.js才能拿到shareTicket
	wx.showShareMenu({
		withShareTicket: true,
		complete: function(){
			console.log('showShareMenu')
		}
	})
	
	
	//获取app.js拿到的shareTicket，后台解密拿到getOpenGId
	//setTimeout原因是 page的onShow有时会先于app里的onShow执行
	let that = this
	setTimeout(function() {
		let shareTicket_data = getApp().globalData.shareTicket_data
		console.log('recommend shareTicket_data', shareTicket_data, getApp().globalData)
		if(shareTicket_data){
			console.log(80,shareTicket_data, shareTicket_data.encryptedData, shareTicket_data.iv)
			// 后台解密，获取 openGId
			let encrypted_data = shareTicket_data.encryptedData,
				iv = shareTicket_data.iv
			api.getOpenGId({ encrypted_data, iv }, true)
			.then(res => res.data)
			.then(data => {
				if (data.code) { return Common.alert(data.message) }

				console.log('getOpenGId',data, data.data.openGId)
				that.setData({'openGId': data.data.openGId})
			})

		}
	}, 500)
	
},
```

**2/2.页面使用**
```
<open-data type="groupName" open-gid="{{openGId}}"></open-data>
```


------------



**-其它非必要设置-**
**分享时，也可以拿shareTicket，解密所分享的群名**
```javascript
    onShareAppMessage: function () {
        let that = this
        return {
            title: "好友推荐",
            path: 'pages/recommend/recommend',
            success(res) {
                wx.getShareInfo({
                    shareTicket: res.shareTickets[0], //注意：此处拿到的是数组，跟app.js里拿到的居然不一样结构！！
                    success(res) {
                        console.log('shareTicket',res)
                        console.log('encryptedData',res.encryptedData)
                        console.log('iv',res.iv)
                        that.setData(res)

                        // 后台解密，获取 openGId
                        let encrypted_data = res.encryptedData,
                            iv = res.iv
                        api.getOpenGId({ encrypted_data, iv }, true)
                        .then(res => res.data)
                        .then(data => {
                            if (data.code) { return Common.alert(data.message) }
                            
                            console.log('getOpenGId',data, data.data.openGId)
                            that.setData({'openGId': data.data.openGId})
                        })
                    }
                })
            }
        }
    }
```
