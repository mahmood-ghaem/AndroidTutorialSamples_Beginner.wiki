![Custom Toast View](https://github.com/mahmood-ghaem/AndroidTutorialSamples_Biginner/blob/master/Custom_Toast_View/screenshot.gif)

> Please don't change the folder name (Custom_Toast_View).

```java
    /**
     * this method call with button click
     */
    public void clickFunc(View view)
    {
        LayoutInflater inflater = getLayoutInflater();

        View layout = inflater.inflate(R.layout.custom_toast,null);
        /**
         * In this page https://developer.android.com/guide/topics/ui/notifiers/toasts
         * They have said to use this line instead of the top line both of them work correctly
         * View layout = inflater.inflate(R.layout.custom_toast,(ViewGroup) findViewById(R.id.custom_toast_container));
         */

        TextView text = (TextView) layout.findViewById(R.id.text);
        text.setText("Hi guys! I`m custom Toast.");

        Toast toast = new Toast(getApplicationContext());
        toast.setGravity(Gravity.CENTER_VERTICAL, 0, 0);
        toast.setDuration(Toast.LENGTH_LONG);
        toast.setView(layout);
        toast.show();

    }
```
and there is a xml file in layout folder this is our custom layout that inflate in main activity.

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/custom_toast_container"
    android:orientation="horizontal"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:padding="8dp"
    android:background="#DAAA"
    >
    <ImageView android:src="@drawable/android"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginRight="8dp"
        />
    <TextView android:id="@+id/text"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textColor="#FFF"
        />
</LinearLayout>
```