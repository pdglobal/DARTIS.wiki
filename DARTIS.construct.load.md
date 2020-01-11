Usage:

`
String[] key = DARTIS.construct.load(keys.generate());
`

Demo:

`
String keyRaw = keys.generate(); // generate a key file blueprint string
`

`
String[] key = construct.load(keyRaw); // load the key into memory for use
`

`
System.out.println(new String(DARTIS.crypt.extract(DARTIS.crypt.inject("Some text".getBytes(), key), key))); // Encrypt some text by converting it to a byte array then decrypting it, converting it back to a string, and displaying the string.
`