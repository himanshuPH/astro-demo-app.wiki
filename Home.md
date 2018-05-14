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

Add the dependency in app build.gradle

```
dependencies {
	        implementation 'com.github.DelveLogic:astro-demo-app:0.0.3'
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
            dashaData.getPlacesAsync("new", object : DashaCallback<List<Place>> {
                override fun onSuccess(data: List<Place>) {
                    val place = data[0]
                    val generateNewRequestBody = GenerateNewRequestBody(place.place,"3","5","1990","18","30",place.latitude,place.longitude,true)

//there is merchant key that u need to pass in every method which is for now empty as seen below

                    dashaData.getGenerateNewResponseAsync("",generateNewRequestBody, object : DashaCallback<GenerateNewResponse> {
                        override fun onSuccess(data: GenerateNewResponse) {
                            generateNewResponse = data
                            kpChartHashMap.put("kpChart", generateNewResponse.mKpChartList)
                            cuspHouseHashMap.put("cuspHouse", generateNewResponse.mCuspHouseList)
                            kpChartCuspHashMap.put("kpChartCusp", generateNewResponse.mKpChartCuspList)
                            cuspHouseCuspHashMap.put("cuspHouseCusp", generateNewResponse.mCuspHouseCuspList)
                            mahadashaModelHashMap.put("mahadashaModel", generateNewResponse.mMahaDashaModelItemList)
                            mainMahadashaListHashMap.put("mainMahadashaList", generateNewResponse.mMainMahaDashaList)
                            onlineResultHashMap.put("onlineResult", generateNewResponse.mOnlineResult)
                            paramForPerskvHashMap.put("paramForPerskv", generateNewResponse.mParamForPerskv)
                            paramForProdHashMap.put("paramForProd", generateNewResponse.mParamForProd)
                            val intent = Intent(this@MainActivity, MainDashaActivity::class.java)
                            startActivity(intent)

                        }

                        override fun onError(e: Throwable) {
                            Log.e("onError", e.message)
                        }
                    })
                }

                override fun onError(e: Throwable) {
                    Log.e("onError", e.message)
                }
            })

        }
    }

    override fun onDestroy() {
        super.onDestroy()

//call clear() method in onDestroy in Activity and onDestroyView in Fragment
        dashaData.clear()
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

Clear dashaData in onDestroy or onDestroyView:

override fun onDestroy() {
        super.onDestroy()
        dashaData.clear()
    }

override fun onDestroyView() {
        super.onDestroyView()
        dashaData.clear()
    }


All other methods can be called in this way. 