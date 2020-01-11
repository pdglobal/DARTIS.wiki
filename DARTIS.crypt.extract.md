Usage:

> byte[] returnData = DARTIS.crypt.extract(String[] encryptedData, String[] keyFileBlueprint)
***
> `
String[] key = construct.load(keys.generate());
`
> 
> `
String encryptedData = DARTIS.crypt.inject("Hello World".getBytes(), key);
`
> 
> `
DARTIS.crypt.extract(encryptedData, key);
`

Demo:

> `
String[] key = construct.load(keys.generate()); //generate a key file blueprint to use and load it into memory
`
> 
> `
String encryptedData = DARTIS.crypt.inject("Some text".getBytes(), key); // turn "Some text" to binary data and encrypt it with the loaded key file blueprint
`
> 
> `
byte[] decryptedData = DARTIS.crypt.extract(encryptedData, key); // turn the encrypted data back to binary using the loaded key file blueprint
 `
>
>`
String text = new String(decryptedData); //Convert the binary data back to a string (this will return "Some text")
`
>
>`
System.out.println(text); // print out the text ("Some text")
`