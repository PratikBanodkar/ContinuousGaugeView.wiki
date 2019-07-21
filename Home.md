Welcome to the ContinuousGaugeView wiki!

This app demonstrates a simple gauge view implemented as a custom view in Android.

All you have to do is specify the number of sections you need on your gauge and define the colors for each of those sections.

### Steps to use ContinuousGaugeView:
1. Add the layout in your activity/fragment's XML file using the below tag:

```
<com.example.continuousgaugedemo.ContinuousGaugeView
android:id="@+id/continuousGaugeView1"
android:layout_width="130dp"
android:layout_height="130dp"
android:layout_marginStart="16dp"
android:layout_marginTop="16dp"
app:gaugeStyle="FULL"
app:layout_constraintBottom_toBottomOf="parent"
app:layout_constraintEnd_toEndOf="parent"
app:layout_constraintHorizontal_bias="0.0"
app:layout_constraintStart_toStartOf="parent"
app:layout_constraintTop_toTopOf="parent"
app:layout_constraintVertical_bias="0.0" />
```
2. In attrs.xml create a custom attribute as follows:-
```
<resources>
    <declare-styleable name="ContinuousGaugeView">
        <attr name="gaugeStyle" format="string"/>
    </declare-styleable>
</resources>
```
3. Get a reference to your ContinuousGaugeView view object in Java code and initialize it:-
```
 private void initializeGauge1() {
        continuousGaugeView1 = findViewById(R.id.continuousGaugeView1);
        continuousGaugeView1.setNumberOfSections(3);
        continuousGaugeView1.setSectionLimitValues(new double[]{30,50,100});
        continuousGaugeView1.setSectionColors(new int[]{R.color.good,R.color.fair,R.color.poor});
        continuousGaugeView1.setBackgroundArcColor(getResources().getColor(R.color.gaugeGreyColor));
    }
```
4. To update the gauge with new value:-
```
continuousGaugeView1.setValue(Float.parseFloat(editText.getText().toString()));
```
5. To animate the gauge updation:-
```
private void animateGauge1(){
        GaugeAnimation animation = new GaugeAnimation(continuousGaugeView1);
        animation.setDuration(1000);
        continuousGaugeView1.startAnimation(animation);
    }
```