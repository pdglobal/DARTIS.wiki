Usage:

`
String[] key = construct.load(keys.generate());
String encryptedData = DARTIS.crypt.inject("Hello World".getBytes(), key);
DARTIS.crypt.extract(encryptedData, key);
`

Demo:

`
String[] key = construct.load(keys.generate()); //generate a key file blueprint to use
`

`
System.out.println(new String(DARTIS.crypt.extract(DARTIS.crypt.inject("Some text".getBytes(), key), key))); // Encrypt some text by converting it to a byte array then decrypting it, converting it back to a string, and displaying the string.
`