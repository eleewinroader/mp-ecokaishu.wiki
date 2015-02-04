## Summary

### Target Pages

* https://www.eco-kaishu.jp/campaign/aucfan
* https://www.eco-kaishu.jp/campaign/aucfan/confirm
* https://www.eco-kaishu.jp/campaign/aucfan/thanks

### Purpose

To apply for the Aucfan users who purchase items through www.eco-auc.jp
It is a temporary form displaying 2/7 - 2/23

###  Goal
1. Create and display a form following requirements
2. Place a simple and designed view to figure the form on the top of form

### Target user
The Aucfan users who purchase items through www.eco-auc.jp
and want to collect them directly in the Ecoland recycle shop

### Appealing points
To inform what the form is and how the user can apply easily and simple

### Concept

Easy and Simple, based on white

### Screen mocks

* Input

![150204_aucfan_mock_1](https://cloud.githubusercontent.com/assets/6733350/6033819/fb255080-ac5d-11e4-9749-03103702f9db.gif)

* Confirm

![150204_aucfan_mock_2](https://cloud.githubusercontent.com/assets/6733350/6033816/f71684a0-ac5d-11e4-9f73-2d8fa56f7f9f.gif)

* Thanks

![150204_aucfan_mock_3](https://cloud.githubusercontent.com/assets/6733350/6033817/f73326c8-ac5d-11e4-90f0-5eef23a2750c.gif)

### Results

#### Form 
* page-contact2.php
* page-contact2-confirm.php
* page-contact2-thanks.php
* contact2-form.php
* contact2-post.php
* contact-form.php
* function.php

#### CSS
* /assets/css/fullwidth.css

### Functional requirements

#### 1. Form method

post

#### 2. Form flow

Input > Confirm > Thanks 

##### Url
* Input : https://www.eco-kaishu.jp/campaign/aucfan/
* Confirm : https://www.eco-kaishu.jp/campaign/aucfan/confirm
* Thanks : https://www.eco-kaishu.jp/campaign/aucfan/thanks

#### 3. Form elements

1. 会員番号 (User ID)
    * Type : input text 
    * Name : afUserID
    * Placeholder : 例) 123456789
    * required
    * 
2. お名前 (User name)
    * Type : input text
    * Name : afUserName
    * Placeholder : 例) エコ花子
    * required

3. 電話番号 (User phone number)
    * Type : input text
    * Name : afUserPhone
    * Placeholder : 例) 00012345678
    * required

4. 引き取り希望日 (Dates to colletc)
    * Type : input checkbox
    * Name : afUserCltDate
    * Value : 0,1,2,3
    * Label : 2月15日(日),16日(月),22日(日),23日(月)
    * required

5. 個人情報の取扱について (Privacy policy)
    * Type : checkbox
    * Name : agreeLaw
    * Value : 同意
    * Label : 上記個人情報の取扱について同意しました
    * required

6. サービス申込を確認する(Submit)
    * Type : input submit
    * Value : お問い合わせ内容を確認する


#### 4. Restore the values to DB

##### posts

| post_type | post_title | post_status |
|:----:|:----:|:----:|
| af |A(YYYY)-(PC)-0_00【MMDDHHXXX】 | draft |

Need to
* create a new custom post type, named af
* edit the function `cmsTitle()` to set the post_title

##### post_meta

| afInfo01 | afInfo02  | afInfo03 | afInfo04 | 
|:----:|:----:|:----:|:----:|
| string | string | string | array |
| (afUserID) | (afUserName) | (afUserPhone) | (afUserCltDate) | 

#### 5. Send data by the to all interested parties

The mail includes

##### From
mail_contact@eco-land.jp

##### To


##### Subject

```
【直接引取りキャンペーン】申込が完了いたしました
```

##### Message

```
会員番号：(afUserID)
お名前：(afUserName)
電話番号 : (afUserPhone)
引き取り希望日 : (afUserCltDate)
申込時刻：(DATE)
受付番号：(Form receipt number)
```

#### 6. Add "直接引取りキャンペーンについて" to contacform 

Add a value, "直接引取りキャンペーンについて", to array `$questKinds` in`contact-form.php`
to a user can contact about troubles and problems.

### Unfunctional requirements
