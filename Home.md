# astro_demo_app 

### Steps to use the library : 

Add it in your root build.gradle at the end of repositories:

```
allprojects {
		repositories {
			...
			maven { url 'https://jitpack.io' }
		}
	}
```

Add the dependency

```
dependencies {
	        implementation 'com.github.DelveLogic:astro-demo-app:0.0.1'
	}
```

This is a demo android app for the implementation of astro dasha Library. 

The launcher screen of the app shows a button for which on clicked hits generate new API. The response of the generate new API will act as request parameters for the dasha types.

A sample code for generateNewResponse API is (In Kotlin)

```

class MainActivity : AppCompatActivity() {

    var generateNewRequestBody: GenerateNewRequestBody? = null
    var generateNewResponse = GenerateNewResponse()
    var dashaData = DashaData()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        dasha_btn.setOnClickListener {
            var intent = Intent(this, MainDashaActivity::class.java)

            // Here in the demo app, the request params are hardcoded but you need to take input from the user.

            generateNewRequestBody = GenerateNewRequestBody("New Delhi [India]", "3", "5", "1990", "18", "0", "82.30E", "82.30", "28:36", "77:12E", "28:36N", "77:12", "K", "all", "hindi", 1, 22, false, false, false, "OM", "New Product", 0)
            var userId = ""

            dashaData.getGenerateNewResponse(generateNewRequestBody!!, userId, object : DashaCallback<GenerateNewResponse> {
                override fun onSuccess(data: GenerateNewResponse) {
                    generateNewResponse = data

                    // Here we are saving all the data that we are getting from the generateNew API because they 
                    //will be used later on for other dasha requests. This data is to be managed for further use.

                    kpChartHashMap.put("kpChart", generateNewResponse.mKpChartList)
                    cuspHouseHashMap.put("cuspHouse", generateNewResponse.mCuspHouseList)
                    kpChartCuspHashMap.put("kpChartCusp", generateNewResponse.mKpChartCuspList)
                    cuspHouseCuspHashMap.put("cuspHouseCusp", generateNewResponse.mCuspHouseCuspList)
                    mahadashaModelHashMap.put("mahadashaModel", generateNewResponse.mMahaDashaModelItemList)
                    mainMahadashaListHashMap.put("mainMahadashaList", generateNewResponse.mMainMahaDashaList)
                    onlineResultHashMap.put("onlineResult", generateNewResponse.mOnlineResult)
                    paramForPerskvHashMap.put("paramForPerskv", generateNewResponse.mParamForPerskv)
                    paramForProdHashMap.put("paramForProd", generateNewResponse.mParamForProd)

                    startActivity(intent)

                }

                override fun onError(e: Throwable) {
                    Exception(e)

                }
            })


        }
    }
}

```

Astro Dasha Library consists of several dasha types to show the dasha texts. These dasha types are as follows : 
1. Horoscope
            
2. Current Mahadasha Fal
            
3. Current Antardasha Fal

4. Yog Yuti
            
5. Health
            
6. Married Life
            
7. Occupation
            
8. Parents
            
9. Children
## In order to use the library, the user needs to create an object of DashaData Class.
## Following are the methods of the DashaData class
* getHoroscopeResponse
* getHoroscopeResponseAsync

* getCurrentMahadashaFal
* getCurrentMahadashaFalAsync

* getCurrentAntardashaFal
* getCurrentAntardashaFalAsync

* getYogYutiResponse
* getYogYutiResponseAsync

* getMarriedLifeResponse
* getMarriedLifeResponseAsync

* getOccupationResponse
* getOccupationResponseAsync

* getParentsResponse
* getParentsResponseAsync

* getChildrenResponse
* getChildrenResponseAsync


Every dasha type consists of 2 methods - One for synchronous call and one for asynchronous calls.

A sample for getting dasha responses is as follows. 

```
   var dashaData = DashaData()
   var dashaResponse: String? = null

dashaData.getHoroscopeResponse(HoroscopeRequestBody(kpChartValue, onlineResultValue, paramForPerskvValue), object : DashaCallback<HoroscopeResponse> {
                override fun onSuccess(data: HoroscopeResponse) {

                    dashaResponse = data.luckyDayValue  <-- Sample Response from getHoroscopeResponse

                }

                override fun onError(e: Throwable) {
                    Exception(e)
                }
            })


dashaData.getCurrentMahadashaFal(CurrentMahadashaFalRequestBody(kpChartValue, cuspHouseCuspValue, mainMahadashaListValue, onlineResultValue, paramForPerskvValue, paramForProdValue), object : DashaCallback<CurrentMahadashaFalResponse> {
                override fun onSuccess(data: CurrentMahadashaFalResponse) {
                    dashaResponse = data.mahadashaText <--  Sample Response from getCurrentMahadashaMethod
                    
                }

                override fun onError(e: Throwable) {
                    Exception(e)
                }

            })
```

All other methods can be called in this way. 