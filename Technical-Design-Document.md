# Content version history

| Time        | Version     |   Author    | Changes                |
| ----------- | ----------- | ----------- | -----------------------|
| 10/4/2021   | 0.0         | Dwiki       | Initial document       |

# Table of Content

# 1. Introduction

Incremental game ini adalah sebuah game clicker incremental, dimana player dibisa menekan layar untuk mendapatkan gold, serta mengupgrade dan unlock resource-resource yang bisa menaikkan pemasukan gold. Game ini akan mengimplementasikan perhitungan matematis didalamnya untuk menghitung gold yang didapatkan oleh player, serta implementasi Firebase untuk menyimpan progress dan analytics ke cloud.

### 1.1 Purpose & Objective

Incremental game ini ditargetkan pada orang yang menyukai permainan incremental atau clicker atau idle game, dan dapat dimainkan pada saat istirahat aktivitas maupun pada saat bersamaan dengan aktivitas lainnya. Tujuan utama atau objective dari game ini adalah untuk mendapatkan gold setinggi-tingginya, dengan meng-upgrade dan unlock resource-resource yang telah disediakan. Pemain dapat melakukan tap pada layarnya untuk mendapatkan gold, serta mendapatkannya secara pasif setiap detiknya dari 10% tap gold tersebut.

### 1.2 Project Scope

Pada Incremental Game ini akan diimplementasikan fitur-fitur sebagai berikut:
- Mendapat gold dari tap mouse / touch
- Mendapat gold pasif
- Visualisasi text gold yang didapat dari tap
- Menampilkan resource pada interface
- Animasi coin
- Upgrade resource
- Unlock resource
- Load save progress secara local
- Load save progress dan analytics dengan cloud

# 2. Technical Overview

### 2.1 Target System Requirements

Platform/OS: Android Minimum 4.1 API Level 16
RAM: 512MB

### 2.2 Tools Used

| Users        | Tool             |   Use                           |
| ------------ | ---------------- | ------------------------------- |
| Programmer   | Java SDK         | jdk_v1.8.0 and jre_v1.8.0       |
| Programmer   | Unity            | Version 2018.3.3f1              |
| Programmer   | Android SDK      | Version API 30                  |

### 2.3 Engines & Middleware

Game ini akan dibuat menggunakan game engine Unity dengan workspace 2D. Sehingga semua UI dan gameobject yang ada berasal dari Unity.

### 2.4 File Format

| Type             | Format           | Description                     |
| ---------------- | ---------------- | ------------------------------- |
| **Sprites**      | .png             | Image/picture in game           |
| **Code Scripts** | .cs              | Game script                     |
| **Game Scene**   | .unity           | Game scene to store game object |

### 2.5 Technical Code

|          -               |           -            |
| ------------------------ | ---------------------- |
| **Platform**             | Android phone/mobile   |
| **Programming language** | C#                     |


# 3.  Technical Feature

## 3.1 Mendapat gold dari tap mouse / touch

Pada game, player bisa mendapatkan gold dari mentap layar, dan gold dihitung berdasarkan resource output yang terunlock.

- ### 3.1.1 Solution 1
Area tap akan dibuat dalam bentuk UI dengan area yang stretch dan mengimplement interface IPointerDownHandler pada classnya. Setelah itu melakukan perhitungan gold pada output resource yang ada.
- ### 3.1.2 Solution 2
Area tap dibuat dalam bentuk GameObject dengan memasang collider dan menggunakan fungsi OnMouseDown pada classnya. Setelah itu melakukan perhitungan gold pada output resource yang ada.
- ### 3.1.3 Selected Implementation
Implementasi dengan interface IPointerDownHandler dengan UI strectch akan digunakan karena UI tersebut akan secara otomatis menyesuaikan dengan layar. Selain itu, menggunakan collider tambahan juga akan memakan power lebih banyak ketimbang menggunakan eventsystem.

## 3.2 Mendapat gold pasif

Dalam game, player akan mendapatkan gold pasif dari sebagian kecil pendapatan gold aktifnya.

- ### 3.2.1 Solution 1
Gold pasif akan diberikan timer untuk menambah goldnya, dan menggunakan Time.unscaledDeltaTime untuk perhitungan timer. Gold akan dihitung dari x persen dari pendapatan gold tap.
- ### 3.2.2 Solution 2
Memberi player gold pasif menggunakan InvokeRepeating dengan selang waktu tertentu. Gold akan dihitung dari x persen dari pendapatan gold tap.
- ### 3.2.3 Selected Implementation
Implementasi dengan menggunakan library Time yang disediakan unity dipilih dikarenakan cara tersebut lebih efisien dibanding menggunakan Invoke.

