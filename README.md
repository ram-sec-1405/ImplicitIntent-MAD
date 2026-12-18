# Ex.No:2a Develop program to create a text field and a button “Navigate”. When you enter “www.gmail.com” and press navigate button it should open google page using Implicit Intents.
## AIM:
To create a navigate button using Implicit Intent to display the gmail page using Android Studio.

## EQUIPMENTS REQUIRED:
Latest Version Android Studio

## ALGORITHM:
Start the program.
Create a new Android project in Android Studio.
Design the layout with an EditText field to enter a website URL and a Button labeled Navigate.
Initialize the text field and button in the MainActivity.
Set an OnClickListener for the Navigate button.
Read the URL entered by the user in the text field.
If the URL does not contain https:// or http://, add https:// to it.
Create an implicit intent using Intent.ACTION_VIEW.
Convert the URL into a Uri and set it as the intent data.
Call startActivity(intent) to open the website in a suitable browser.
Run the application and enter www.gmail.com in the text field.
Click the Navigate button and verify that the website opens in the browser.
Stop the program.

## PROGRAM:

# Developed by: RAMPRASATH R
# Registeration Number : 212223220086
```
package com.example.pmd2a;

import android.content.Intent;
import android.net.Uri;
import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.activity.EdgeToEdge;
import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    private EditText editTextUrl;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        EdgeToEdge.enable(this);
        setContentView(R.layout.activity_main);

        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        editTextUrl = findViewById(R.id.editTextUrl);
        Button btnClick = findViewById(R.id.btnClick);

        // Open the URL entered in EditText using Implicit Intent when clicked
        btnClick.setOnClickListener(v -> {
            String url = editTextUrl.getText().toString().trim();
            if (url.isEmpty()) {
                Toast.makeText(MainActivity.this, "Please enter a URL", Toast.LENGTH_SHORT).show();
            } else {
                openWebPage(url);
            }
        });
    }

    private void openWebPage(String rawUrl) {
        String formattedUrl = (rawUrl.startsWith("http://") || rawUrl.startsWith("https://"))
                ? rawUrl : "https://" + rawUrl;
        try {
            Intent intent = new Intent(Intent.ACTION_VIEW, Uri.parse(formattedUrl));
            startActivity(intent);
        } catch (Exception e) {
            Toast.makeText(this, "Unable to open link", Toast.LENGTH_SHORT).show();
        }
    }
}
```

## OUTPUT
<img width="1366" height="768" alt="pmd-2a-2" src="https://github.com/user-attachments/assets/5cbcd645-6622-4758-a44f-a66ad7c0eb0a" />
<img width="1366" height="768" alt="Untitled" src="https://github.com/user-attachments/assets/7077b39d-2055-46df-b64b-9a341213b05e" />
<img width="1366" height="768" alt="PMD 2A -1" src="https://github.com/user-attachments/assets/29f4e49e-072f-4bcc-b37d-2efd0106bfb2" />




## RESULT
Thus a Simple Android Application create a navigate button using Implicit Intent to display the gmail page using Android Studio is developed and executed successfully.


