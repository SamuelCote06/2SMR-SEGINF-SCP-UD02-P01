# UD02 - Criptografía
## Prueba práctica evaluable

- **Nombre y apellidos:**Samuel Cote Prieto**
- **Grupo:** 2SMR
- **Fecha:**09/12/2'26**
- **Sistema usado:** Kali / Windows

## Tarea 1 · César
- **Clave:**17**
- **Mensaje en claro:**LA CRIPTOGRAFIA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACION**
- **Cómo la he encontrado:**En cyberchef ponemos la operacion Rot13 y vamos cambiando de numero hasta que tenga sentido la frase.

![tarea1](./Ejercicio1.png)

## Tarea 2 · Vigenère
- **Mensaje en claro:**EL CIFRADO SIMETRICO USA UNA SOLA CLAVE**
- **Operación usada:**Vigenere Decode, con clave SEGURA**
- **¿Por qué es más difícil de romper que César?:** Porque varia que letra es cada letra, y clave Cesar una letra siempre se cambia por otra.

![tarea2](./Ejercicio2.png)

## Tarea 3 · Cifrado simétrico
```
echo "mensajeclaro: LA CRIPTOGRAFIA PROTEGE LA CONFIDENCIALIDAD DE LA INFORMACION > confidencial_SAMUELCOTEPRIETO.txt
cat confidencial_SAMUELCOTEPRIETO.txt
gpg -c --cipher-algo AES256 confidencial_SAMUELCOTEPRIETO.txt
file confidencial_SAMUELCOTEPRIETO.txt.gpg
gpgconf --kill gpg-agent
gpg -o confidencial_SAMUELCOTEPRIETO_recuperado.txt -d confidencial_SAMUELCOTEPRIETO.txt.gpg
cat confidencial_SAMUELCOTEPRIETO_recuperado.txt
```
- **¿Qué algoritmo indica el archivo cifrado?:**El algoritmo de cifrado es AES-256
- **Problema al enviarlo a otra persona:**Que si no tiene la clave no puede descifrarla y puede ser que al mandarle la clave alguien que este por la red lo escuche y descifre el tambien el mensaje.

![tarea3](./Ejercicio%203.1.png)
![tarea3.1](./Ejercicio3.2.png)

## Tarea 4 · Integridad
| Archivo | SHA-256 | ¿Coincide? |
|---|---|---|
| presupuesto_1.txt |aca557ba8d3b933ff0f5d0a0e8a35b2ad8b4fdf5611e3f069e8b7cf1c71bae50  | |
| presupuesto_2.txt | e638256b6bc698b744c27d3b5d2aa601e73ac210d610c40cd73c148c08434073  | |
| presupuesto_3.txt | a0e8e2e6729ce542b314632a7de60b42ce3769d981ed74c721e8353cc7c67cf8  | |

- **Presupuesto auténtico:**
- **Qué se ha modificado en los otros:**
- **Propiedad del hash y por qué otro canal:**

![tarea4](./Ejercicio4.png)

## Tarea 5 · Mensaje cifrado y firmado
```
(comandos usados)
```
- **Huella de la clave del profesor/a:**  ¿Coincide con la de la pizarra? Sí / No
- **Clave usada para cifrar:**
- **Clave usada para firmar:**
- **Clave con la que el profesor/a descifra:**
- **Clave con la que el profesor/a verifica la firma:**

![tarea5](tarea5.png)
