## Overview
This week focused on adding map and location features: displaying the user’s current position, showing nearby trucks as map markers, and publishing vendor location updates to Firestore.

## Completed
* Added Google Maps SDK integration.
* Implemented location permissions request flow (foreground).
* Display user location on the map and center camera.
* Show truck markers from a placeholder/local data source.
* mented vendor location publish stub (writes {lat, lon, ts} to trucks/{truckId}/location in Firestore).
* Wireframe for Map UI and Truck Details created.

## Files / Paths to Commit
app/src/main/AndroidManifest.xml              # permissions + maps API meta-data
app/build.gradle.kts                          # maps dependency
app/src/main/java/com/codyhassey/truckmate/ui/home/MapScreen.kt
app/src/main/java/com/codyhassey/truckmate/ui/home/TruckDetail.kt
app/src/main/java/com/codyhassey/truckmate/location/LocationManager.kt  # fused provider wrapper
app/src/main/res/layout/ (if any XML used)
docs/week4-map-wireframes.png                 # wireframe images/screenshots

## Key Code Snippet Examples

### AndroidManifest.xml
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<meta-data
    android:name="com.google.android.geo.API_KEY"


### MapScreen.kt
val mapProperties = remember { mutableStateOf(MapProperties(isMyLocationEnabled = hasLocationPermission)) }
GoogleMap(
  modifier = Modifier.fillMaxSize(),
  properties = mapProperties.value,
  cameraPositionState = cameraPositionState
) {
  markers.forEach { truck ->
    Marker(position = LatLng(truck.lat, truck.lon), title = truck.name)
  }
}

## Test Checklist
*  Grant/deny location permission flows verified.
*  Map centers on last known location.
*  Markers load correctly from test Firestore dataset.
*  Vendor location writes successfully to Firestore (use console to verify).
*  App handles GPS off and no-network gracefully.