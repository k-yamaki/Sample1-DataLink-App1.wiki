複数のアプリで共同して運用

1.アプリから別のアプリを起動  
　アプリ１からアプリ２を起動する。  
　・アプリ２に、アプリ名を設定  
　　URLスキームで、アプリ名を設定する。  
　　info.plistで、URL types > item0 > URL Schemes > item0にApp1を設定  
　・アプリ１に、アプリ２を起動  
　　UIApplication.shared.openで、アプリを起動  
  
2.複数のアプリでデータを連携  
　App Groupsを作る  
　共有するアプリで、App Groupsを設定。  
　PROJECTのTARGETSで、「Signing&Capabilities」で、「+Capability」をクリック。  
　App Groupsをクリック。  
　group.com.hiroshimamm.keiji.yamakiを指定  
