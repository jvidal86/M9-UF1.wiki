# Welcome to the M9-UF1 wiki!


#### Documentació de Java sobre Criptografia
La informació sobre com funciona la (JCA) es troba en la [documentació](https://docs.oracle.com/javase/9/security/java-cryptography-architecture-jca-reference-guide.htm#JSSEC-GUID-2BCFDD85-D533-4E6C-8CE9-29990DEB0190)


## Encriptació Simètrica / Clau Privada

## Encriptació Asimètrica / Clau Pública

El procediment estandard per a encriptar i desencriptar en java és:

1. Generar les claus publica i privada amb un algoritme concret:
2. Inicialitzar l'encriptador amb la clau privada i l'algpritme apropiat
3. Executar l'encriptador
4. Inicialitzar el desencriptador amb la clau publica i l'algoritme apropiat
5. Executar el desencriptador


### Java

Exemple amb l'algoritme RSA i possibilitat d'escollir longitud de clau i encriptació segura.

Pots accedir al codi complet [aquí](https://github.com/jvidal86/M9-UF1/blob/main/Exemple02RSA.java)

* Generar les claus

```java
KeyPairGenerator keyPairFactory = KeyPairGenerator.getInstance("RSA");
keyPairFactory.initialize(1024); // >1024 strong encription

KeyPair keys = keyPairFactory.generateKeyPair();
PrivateKey privateKey = keys.getPrivate();
PublicKey publicKey = keys.getPublic();
```

* Inicialitar l'encriptador

```java
Cipher cipher = Cipher.getInstance("RSA");
cipher.init(Cipher.ENCRYPT_MODE, privateKey);
```

* Executar
Mostrarem dues maneres de codificar. La primera és "senzilla" però no podem obtenir una visualitació *human-readable* del missatge encriptat.
Utilitzarem el sistema de codicifació Base64 ([Base64-vikipedia](https://ca.wikipedia.org/wiki/Base64))

```java
String encryptedMessage = Base64.getEncoder().encodeToString(cipher.doFinal(missatge.getBytes()));
System.out.println("Encrypted: " + encryptedMessage);
```

La segona versió és la "senzilla" utiltizant l'array de bytes que retorna `dofinal()` i la classe `String`.

```java
byte[] encryptedMessage = cipher.doFinal(missatge.getBytes());
System.out.println("Encrypted: " + hex(encryptedMessage));
```
*Nota: La funció hex la hem definit al codi per a visualitzar els bytes.*

* Desencriptar

* Executar la desencriptació

#### Limits de la Encriptació

Utilitzant l'algoritme RSA de manera directa (PKCS#1 "old-style") amb una clau de *n* bits, podem encriptar missatges de *floor(n/8)-11* bytes.
Per exemple, per a una clau de 1024 bits (128 bytes) podem encriptar un màxim de 117 bytes.

(read more: [stackoverflow](https://stackoverflow.com/questions/5583379/what-is-the-limit-to-the-amount-of-data-that-can-be-encrypted-with-rsa) )

## Message Digest

## Signatura Digital