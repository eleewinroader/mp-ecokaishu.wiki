

## Summary

### Target Pages

* http://www.eco-kaishu.jp/
* http://www.eco-kaishu.jp/staff/XXXX

### Purpose

### Goal

### Target user

Prospective customers who get rid of unwanted items

### Appealing points 

### Concept

Easy and Simple, based on white

***

## Screen mocks

http://invis.io/6F22OXRRS

***

## Functional requirements

#### 1. Make avaible to post by e-mail

| WHO | WHEN | WHERE | WHAT | HOW |
|:----:|:----:|:----:|:----:|:----:|
| Collecting staffs | Anytime | Wherever | Send e-mail | Following format(1) |

Format(1)

* To : wp@eco-land.jp
* From : Registerd as staff's e-mail
* Contents include
    - Words around 140 letters
    - Only one image

Applying the wordpress plugin "Postie"


#### 2. Restore the contents of e-mail to DB

Texts

| post_type | post_author | post_date | post_contents | post_status |
|:----:|:----:|:----:|:----:|:----:|
| staffwords | (STAFF) | (POSTED DATE) | (TEXT) | publish |

An image

| post_type | post_parent |
|:----:|:----:|
| attachment | (ID of the staffwords post) |

Taxonomy

| authors |
|:----:|
| (STAFF) |

#### 3. Display the recent 6 staffwords at home

![150127_view_home](https://cloud.githubusercontent.com/assets/6733350/5930607/cf87d7ec-a6d4-11e4-82d5-51f9ef3abccd.gif)

* The recent 6 staffwords posts regardless of authors
* Texts
    - without the posted image
    - width the posted date and time
* The profile image and name of the staff
* Link the block of post to the staff page


#### 4. Display the recent 6 staffwords at /staff/XXXX 

![150127_view_staff](https://cloud.githubusercontent.com/assets/6733350/5930598/baa5f9ee-a6d4-11e4-9f2e-f378b465c9bf.gif)

* The profile image and name, belongs, years to enter
* The recent 10 staffwords posts of the staff as default
    - with the posted image and date, time
* Display more posts using Ajax when the "もっと見る" clicked

#### 5. Tweet the best word of the day

| WHO | WHEN | WHERE | WHAT | HOW |
|:----:|:----:|:----:|:----:|:----:|
| A SNS staff | Anytime | On wordpress | Send a tweet | Including contents(1) |

Contents(1)

* Prefix as like "【今日のエコ回収】”
* Texts(post_contents)
* The related image, if exists
* Tweetcard format


******
******


## Unfunctional requirements

### Update the staff list regularlly
### Tweet
### Explain to staffs
