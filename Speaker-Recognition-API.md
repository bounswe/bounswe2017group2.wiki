## What is Speaker Recognition API
 
  Basically this API's principle is similar to a using password.However this API has some different features and it is more appropriate for authenticity because a human has biometric characteristic such as voice,finger and face.Speaker Recognition was developed by using voice.Speaker Recognition has two phases verification and idetification

## Verification

 Voice has unique characteristics that can be used to uniquely identify a person, just like a fingerprint. Using voice as a signal for access control and authentication scenarios has emerged as a new authentication experience for customers.
 In verification phase,system use a phrase for enrollment.While you are enrolling the your voice,data recognize the input and specific phrase.After that specific phrase and unigue voice are saved.Together, both extracted voice features and the chosen phrase form a unique voice signature.   
  
*  Below,you will find an example for verification API.The result of the verification is accept or reject.

// // This sample uses the Apache HTTP client from HTTP Components (http://hc.apache.org/httpcomponents-client-ga/)
import java.net.URI;
import org.apache.http.HttpEntity;
import org.apache.http.HttpResponse;
import org.apache.http.client.HttpClient;
import org.apache.http.client.methods.HttpGet;
import org.apache.http.client.utils.URIBuilder;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.util.EntityUtils;

public class JavaSample 
{
    public static void main(String[] args) 
    {
        HttpClient httpclient = HttpClients.createDefault();

        try
        {
            URIBuilder builder = new URIBuilder("https://westus.api.cognitive.microsoft.com/spid/v1.0/verify?verificationProfileId={verificationProfileId}");


            URI uri = builder.build();
            HttpPost request = new HttpPost(uri);
            request.setHeader("Content-Type", "application/octet-stream");
            request.setHeader("Ocp-Apim-Subscription-Key", "{subscription key}");


            // Request body
            StringEntity reqEntity = new StringEntity("{body}");
            request.setEntity(reqEntity);

            HttpResponse response = httpclient.execute(request);
            HttpEntity entity = response.getEntity();

            if (entity != null) 
            {
                System.out.println(EntityUtils.toString(entity));
            }
        }
        catch (Exception e)
        {
            System.out.println(e.getMessage());
        }
    }
}



## Identification

    

 