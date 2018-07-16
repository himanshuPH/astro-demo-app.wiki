In 0.0.9-beta version, for opening chatDatascreen you have to pass 6 arguments in `createIntent()` method : 
* Context
* style : Custom App theme that you want to apply
* email : user email (necessary for payment,for now you can pass dummy data) 
* mobile no : user mobile number (necessary for payment,for now you can pass dummy data) 
* username
* CurrentAntardashaFalRequestBody


Here  `CurrentAntardashaFalRequestBody` constructor requires 6 argument mentioned below which you will get from `getGenerateNewResponseAsync()/getGenerateNewResponse()` method :

* mainMahaDashaList
* onlineResult
* paramForPerskv
* paramForProd
* kpChart
* cuspHouse

So for creating intent use `createIntent(context: Context?, style: Int, email: String, phoneNumber: String, userName: String, currentAntardashaFalRequestBody: CurrentAntardashaFalRequestBody)` method for starting Chat Screen :
 
Ex:
`startActivity(ChatDetailActivity.createIntent(context,R.style.AppTheme,"himanshu@delvelogic.com","9212223455","Himanshu",currentAntardashaFalRequestBody))`
