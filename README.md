# Ex.No:5 Develop a simple application for proximity sensor using Sensor Manager in android studio.


## AIM:

To develop a sensor application for proximity sensor using sensor manager in Android Studio.

## EQUIPMENTS REQUIRED:

Android Studio(Min.required Giraffe)

## ALGORITHM:

Step 1: Open Android Stdio and then click on File -> New -> New project.

Step 2: Then type the Application name as proximitysensor and click Next. 

Step 3: Then select the Minimum SDK as shown below and click Next.

Step 4: Then select the Empty Activity and click Next. Finally click Finish.

Step 5: Design layout in activity_main.xml.

Step 6: Display process of proximitysensor in android mobile devices.

Step 7: Save and run the application.

## PROGRAM:
```
/*
Program to print the process of proximitysensor in android mobile devices”.
Developed by: Shivasri  S
Registeration Number : 212224220098
*/
```
MainActivity.Java
```
package com.example.proximitysensor;

import android.hardware.Sensor;
import android.hardware.SensorEvent;
import android.hardware.SensorEventListener;
import android.hardware.SensorManager;
import android.os.Bundle;
import android.widget.TextView;
import android.widget.Toast;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity implements SensorEventListener {

    private SensorManager sensorManager;
    private Sensor proximitySensor;
    private TextView tvStatus;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        tvStatus = findViewById(R.id.tvStatus);

        // Get the SensorManager service
        sensorManager = (SensorManager) getSystemService(SENSOR_SERVICE);

        // Get the proximity sensor (default)
        if (sensorManager != null) {
            proximitySensor = sensorManager.getDefaultSensor(Sensor.TYPE_PROXIMITY);
        }

        // Check if the device has a proximity sensor
        if (proximitySensor == null) {
            tvStatus.setText("This device has NO proximity sensor.");
            Toast.makeText(this, "No proximity sensor found", Toast.LENGTH_LONG).show();
        } else {
            tvStatus.setText("Proximity sensor ready.\nMove your hand near the top of the phone.");
        }
    }

    @Override
    protected void onResume() {
        super.onResume();
        // Register the listener when app is in foreground
        if (proximitySensor != null) {
            sensorManager.registerListener(this, proximitySensor, SensorManager.SENSOR_DELAY_NORMAL);
        }
    }

    @Override
    protected void onPause() {
        super.onPause();
        // Unregister to save battery when app is in background
        if (sensorManager != null) {
            sensorManager.unregisterListener(this);
        }
    }

    @Override
    public void onSensorChanged(SensorEvent event) {
        // When proximity sensor value changes
        if (event.sensor.getType() == Sensor.TYPE_PROXIMITY) {
            float distance = event.values[0];
            // Maximum range value means "far" (no object near)
            float maxRange = proximitySensor.getMaximumRange();

            if (distance < maxRange) {
                // Near
                tvStatus.setText("Object is NEAR\nDistance: " + distance + " cm");
                getWindow().getDecorView().setBackgroundColor(getResources().getColor(android.R.color.holo_red_dark));
            } else {
                // Far
                tvStatus.setText("Object is FAR\nDistance: " + distance + " cm");
                getWindow().getDecorView().setBackgroundColor(getResources().getColor(android.R.color.holo_green_dark));
            }
        }
    }

    @Override
    public void onAccuracyChanged(Sensor sensor, int accuracy) {
        // Not needed for this app, but required by the interface
    }
}

```
ActivityXml
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvTitle"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginBottom="40dp"
        android:text="Proximity Sensor"
        android:textSize="28sp"
        android:textStyle="bold" />

    <TextView
        android:id="@+id/tvStatus"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:gravity="center"
        android:text="Waiting for sensor data..."
        android:textSize="22sp" />

</LinearLayout>

```
## OUTPUT

<img width="1719" height="1068" alt="image" src="https://github.com/user-attachments/assets/ab73e191-37a7-42a2-8963-2d493b5e704f" />

<img width="324" height="716" alt="image" src="https://github.com/user-attachments/assets/0a3c37c4-0b32-4d56-b870-cc587f5d351c" />

<img width="327" height="711" alt="image" src="https://github.com/user-attachments/assets/c22e3b32-90c7-4665-b288-2e99992229ca" />



## RESULT
Thus a Simple Android Application to display the details of proximity sensor using sensor manager in Android Studio is developed and executed successfully.
