## How to use new android-color-picker

Firstly, you need to extend your activity from **FragmentActivity** or derived. Secondly, whether with a class variable or using **implements** on your class, you have to add **OnAmbilWarnaListener** in order to receive dialog's _Cancel_and _OK_events.

In order not to lose dialog's listener, check _savedInstanceState_ and set **OnAmbilWarnaListener** listener on a fetched dialog.


`public class MainActivity extends FragmentActivity implements OnAmbilWarnaListener {`
    `private Button mButton;`
    `private static int mColor = 0;`

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);

        mButton = (Button) findViewById(R.id.button);
        mButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                showColorPicker();
            }
        });

        // when activity is re-created, we need to set OnAmbilWarnaListener in order to get callbacks.
        if (savedInstanceState != null) {
            AmbilWarnaDialogFragment fragment = (AmbilWarnaDialogFragment) getSupportFragmentManager().findFragmentByTag("color_picker_dialog");
            if (fragment != null) {
                fragment.setOnAmbilWarnaListener(this);
            }
        }
    }

    @Override
    public void onCancel(AmbilWarnaDialogFragment dialogFragment) {
        Log.d("TAG", "onCancel()");
    }

    @Override
    public void onOk(AmbilWarnaDialogFragment dialogFragment, int color) {
        Log.d("TAG", "onOk(). Color: " + color);

        MainActivity.this.mColor = color;
    }

    /**
     * Shows Color Picker dialog fragment. If color wasn't set previously, use BLUE by default.
     */
    private void showColorPicker() {
        int thisColor = mColor == 0 ? Color.BLUE : mColor;

        // create new instance of AmbilWarnaDialogFragment and set OnAmbilWarnaListener listener to it
        // show dialog fragment with some tag value
        FragmentTransaction ft = getSupportFragmentManager().beginTransaction();
        AmbilWarnaDialogFragment fragment = AmbilWarnaDialogFragment.newInstance(thisColor, android.R.style.Theme_Dialog);
        fragment.setOnAmbilWarnaListener(this);

        fragment.show(ft, "color_picker_dialog");
    }
}