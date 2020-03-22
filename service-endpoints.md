# Endpoint: Checkin
* Method: POST
* tokenHeader : allow
* URL: https://nq7whr1lw7.execute-api.eu-central-1.amazonaws.com/dev/checkin

## Basic structure
```javascript
{
	"checkinType" : "wifi", //wifi, bt, code, gps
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
}
```

## Bluetooth Checkin

```javascript
//BT Checkin
{
	"checkinType" : "bt"
	"timestamp"   : timestamp
	"peers"	      : Object[] // { uuid: String, rssi: float }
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
}
```

## Barcode checkin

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