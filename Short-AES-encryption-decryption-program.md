// this simple program encrypts text using the AES algorithm
// with a randomly-generated key, and then decrypts it

package aes_example;

import javax.crypto.Cipher;
import javax.crypto.KeyGenerator;
import javax.crypto.SecretKey;

public class AES_Example {

    public static void main(String[] args) {
        
        // text to be encrypted

        String plainText = "It is easy to read this.";   

        try {
              
            // set up encryption algorithm
            
            SecretKey mySecretKey = KeyGenerator.getInstance("AES").generateKey();
            Cipher myCypherOut = Cipher.getInstance("AES");
            myCypherOut.init(Cipher.ENCRYPT_MODE, mySecretKey);
            
            // encrypt each byte of the unencrypted text
            
            byte[] cipherTextByte = myCypherOut.doFinal(plainText.getBytes());
            
            // convert encrypted bytes to a String
            
            String cipherText = new String(cipherTextByte);

            // set up decryption
            
            Cipher myCypherIn = Cipher.getInstance("AES");
            myCypherIn.init(Cipher.DECRYPT_MODE, mySecretKey);
            
            // decrypt text
            
            String decryptText = new String(myCypherIn.doFinal(cipherTextByte));

            // Display the original text, the encrypted text, and the decrypted text
            
            System.out.println("PlainText: " + plainText);
            System.out.println("Encrypted Text: " + cipherText);
            System.out.println("Decrypted Text: " + decryptText);
              
            } catch (Exception ex1)
                
                {
                    
                }
     
    }
    
}