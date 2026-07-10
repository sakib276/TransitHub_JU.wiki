# JavaScript Coding Standard

## TransitHub_JU Project

# 1. Naming Convention

## 1.1 Variables, Functions, Instances & Objects

Avoid single letter names. Be descriptive with your naming. Use **lowerCamelCase** when naming variables, objects, functions, and instances.



<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/ff3663fb-b173-48ab-b2b2-07b9d04f7175" width="400"><br>
      <b>eslint: id-length</b>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b9e49bce-e04d-48de-94ae-6310cb031310" width="400"> <br>
      <b>Figure 2: eslint: camelcase/b>
    </td>
  </tr>
</table>


## 1.2 Class and Constructors

Use **PascalCase** only when naming constructors or classes.


<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/12d8d01f-35d9-4cb2-863e-200c743d549a5" width="400"><br>


      <b>`new-cap`</b>
   
  </tr>
</table>


## 1.3 Constants

Constant names use **CONSTANT_CASE**: all uppercase letters, with words separated by underscores.

There is no reason for a constant to be named with a trailing underscore, since private static properties can be replaced by (implicitly private) module locals.

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/b9772e28-d664-46b2-8f85-5739e46f02c1" width="400"><br>



   
  </tr>
</table>

## 1.4 Enum

Enum names are written in **UpperCamelCase**, similar to classes, and should generally be singular nouns.

Individual items within the enum are named in **CONSTANT_CASE**.
<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/97672870-f18d-41f8-bcea-4f1caf493a23" width="400"><br>


  </tr>
</table>




## 1.5 Booleans

Boolean variable names must start with **is**, **has**, or **should**. This removes ambiguity about the variable's type and purpose when reading code.
<table>
  <tr>
    <td align="center">
      
<img  src="https://github.com/user-attachments/assets/e55e8cb8-5ced-4ad7-bdcc-9faaec94e0b7" width="400"><br>


  </tr>
</table>