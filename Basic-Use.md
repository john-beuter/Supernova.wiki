NOTE: For installation please refer to the installation section found in README.md

<h2>Overview</h2>

Supernova provides a simple process for encrypting/obfuscating shellcode using command line arguments. When run without arguments, a user is presented with a list of flags that can be used. Flags can be used in any order. 

![image](https://github.com/john-beuter/Supernova/assets/118081196/7832d857-5c18-4afa-b377-b6e8ff883b70)


<h2> Encrypting a Payload </h2> 

Supernova provides many encryption options for shellcode including: XOR, ROT, RC4, AES (AES-128-CBC, AES-192-CBC, AES-256-CBC), and Chacha20 (Implemented by [@y2qaq](https://twitter.com/y2qaq)). Using these encryption options are simple and easy!

<h3> Encryption Using XOR, ROT, and RC4 </h3> 

XOR, ROT, and RC4 all are provided with similar implementation. Using a command similar to the one shown below, users can use these ciphers with any key length specified. 

[*] NOTE: For XOR the specified key (an integer value) will be the number of hex values used for the key, for ROT the key will be the number of rotations, and for RC4 the key value will represent the length of the passphrase.

XOR Example:

![image](https://github.com/john-beuter/Supernova/assets/118081196/6220985e-d14a-4bec-9d45-6458939c0e80)

ROT Example:

![image](https://github.com/john-beuter/Supernova/assets/118081196/ad8cfcdf-0246-40ba-ba2a-908abe391c85)

RC4 Example:

![image](https://github.com/john-beuter/Supernova/assets/118081196/7ed0844a-a42a-404a-ac8a-e482f5b1873a)



 