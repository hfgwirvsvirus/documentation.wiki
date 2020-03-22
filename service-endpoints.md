# Endpoint: Checkin
* Method: POST
* tokenHeader : allow
* URL: https://nq7whr1lw7.execute-api.eu-central-1.amazonaws.com/dev/checkin

## Basic structure
```javascript
{
	"checkinType" : "wifi", //wifi, bt, code, gps
	"userID       : int
        //futher attributes according to checkin type, see below
}
```

## Wifi Checkin

```javascript
//Wifi Checkin
{
	"checkinType" : "wifi"
	"timestamp"   : timestamp
	"bssids"	  : Object[] // { bssid: String, rssi: float }
	"userID"	  : int
}
```

## Bluetooth Checkin

```javascript
//BT Checkin
{
	"checkinType" : "bt"
	"timestamp"   : timestamp
	"peers"	      : Object[] // { uuid: String, rssi: float }
	"userID"	  : int
}
```

## GPS Checkin

```javascript
//GPS Checkin
{
	"checkinType" : "gps",
	"lon"		  : coord,
	"lat"		  : coord,
	"precision"   : radius/float,
	"timestamp"	  : timestamp
	"hasGPS"	  : bool	
"userID"	  : int
}
```

## Barcode checkin

Returns a JSON object with checkinId and current threat level for specified user ID 

```javascript
//Code Checkin
{
	"checkinType" : "code",
	"enterTime"	  : timestamp,
	"exitTime"	  : timestamp,
	"terminalID"  : int,
	"userID"	  : int
}
```

Return sample:
```javascript
{
    "checkinId": "213d84b4-95b6-473d-b064-3a13b740bee6",
    "threatLevel": 3
}
```