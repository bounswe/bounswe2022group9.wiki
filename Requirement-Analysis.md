**Software Requirements Specification (SRS) for**

* Art Community Platform Project
* Version: 0.0.3
* Date: 15.04.2022

**Prepared by**

* All members of Group 9

**Reviewed by**

* Furkan Özdemir

**Prepared for**
 
* CMPE352 Spring'22

***

## Table of Contents

1. Revision History
2. Introduction

    2.1. Purpose

    2.2. Document Conventions

    2.3. Product Scope

    2.4. References

3. Functional Requirements

    3.1. User Requirements

    3.2. System Requirements    

4. Nonfunctional Requirements
5. Appendix

    Appendix A: Glossary

***

## 1. Revision History

| Name | Date | Reason for Change | Version |
|:----:|:----:|:-----------------:|:-------:|
| Software Requirements Specification | 15.04.2022 | More clarifications | 0.0.3 |
| Software Requirements Specification | 13.04.2022 | Checking conflicts and completeness | 0.0.2 |
| Requirements Analysis | 15.03.2022 | First version | 0.0.1 |

***

## 2. Introduction

### 2.1. Purpose

Due to corona pandemic, the popularity of art galleries and physical exhibition decreased. Therefore the purpose of this project is to give online opportunity for art galleries and exhibitions. 

### 2.2. Document Conventions
    
This document will use the following conventions.

| Name | Convention |
|:----:|:----:|
| Software Requirements Specification | SRS |
| Database | DB |

### 2.3. Product Scope

In this online art gallery project, users will be able to share, comment, like art items and make exhibitions solo or collaboratively on our platform. The platform will protect the art items by issuing copyrights on demand. The platform will offer bidding system on these protected art items. Users can also gain levels and popularity by sharing or commenting art items on this platform. This online art gallery project  will track users’ activities, and based on these activities, the platform will recommend similar artworks or artists of the users’ interests. In addition to online side of this platform, users will be able to open physical exhibitions, and notify its followers via the platform.

### 2.4. References

* Software Requirements Specification Slides of CmpE352 class by Suzan Üsküdarlı
* "IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984 , vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205.
* [Krazytech SRS Sample](https://krazytech.com/projects/sample-software-requirements-specificationsrs-report-airline-database)    


***

## 3. Functional Requirements

### 3.1. User Requirements

#### 3.1.1. Registration
* 3.1.1.1. Guest users shall be able to sign up to the platform with their name, their email account, a username and password.
* 3.1.1.2. Guest users shall be able to sign up with their google accounts. or link their account to their google accounts later.
* 3.1.1.3. Users shall be able to link their platform accounts to their google accounts.
* 3.1.1.4. Users should be able to delete their platform accounts.
* 3.1.1.5. Guest users should have access only to registration and login pages. 

#### 3.1.2. Login
* 3.1.2.1. Users shall be able to log in with their username and their password.
* 3.1.2.2. Users shall be able to log out.
* 3.1.2.3. Users shall be able to change their password if they are logged out. In this case, a confirmation mail will go to their email boxes.
* 3.1.2.4. Users shall be able to change their username and passwords later after logging in.

#### 3.1.3. Art Items
* 3.1.3.1. Users shall be able to share art items.
* 3.1.3.2. Users shall be able to comment on art items.
* 3.1.3.3. Users shall be able to like art items.
* 3.1.3.4. Users should be able to download art items.
* 3.1.3.5. Users shall be able to request and receive a copyright for their art items.
* 3.1.3.6. Users should be able to have a repository for their favorite art items.

#### 3.1.4. Profile
* 3.1.4.1. Users shall be able to have profiles.
* 3.1.4.2. Users shall be able to see art items that he/she shared in his/her profile.
* 3.1.4.3. Users shall be able to add profile picture, description and personal information into their profiles.
* 3.1.4.4. Users shall be able to change profile picture, description and personal information from their profiles.
* 3.1.4.5. Users shall have levels on their profile based on number of comments and number of shared art items.  
* 3.1.4.6. Users shall have popularity on their profile based on number of followers, number of copyrighted items and number of exhibitions.
* 3.1.4.7. Users shall be able to get verified account. 
* 3.1.4.8. Users should be able to see whether their account is verified or not, on their profiles. 

#### 3.1.5. User Follow
* 3.1.5.1. Users shall be able to follow other users.
* 3.1.5.2. Users shall be able to unfollow other users.
* 3.1.5.3. Users should be able to block other users.
* 3.1.5.2. Users shall be able to see the art items of followed users.
* 3.1.5.3. Users shall be able to see the comments of followed users.
* 3.1.5.4. Users shall be able to see the liked art items of followed users.

#### 3.1.6. Exhibitions
* 3.1.6.1. Users shall be able to start online exhibitions solo or collaboratively.
* 3.1.6.2. Users shall be able to start physical exhibitions solo or collaboratively.
* 3.1.6.3. Users shall be able to join collaborative exhibitions of followed users.
* 3.1.6.4. Users shall be able to add art items to online exhibitions.
* 3.1.6.5. Users shall be able to end exhibitions.

#### 3.1.7 Bid
* 3.1.7.1. Users shall be able to start auction on their art items with a starting price.
* 3.1.7.2. Users shall be able to end auction.
* 3.1.7.3. Users shall be able to offer a bid on an art item.
* 3.1.7.4. Users should be able to withdraw their offers.

#### 3.1.8. Search
* 3.1.8.1. Users shall be able to perform semantic search on the website.
* 3.1.8.2. Users shall be able to pick a category for their search(art item, art exhibit, account or all) and get the results starting from the most relevant.
* 3.1.8.3. Users should be able to annotate text or images to clarify any point.

#### 3.1.9 Comments
* 3.1.9.1 Users shall be able to reply to any comment with a comment.
* 3.1.9.2 Users should be able to like comments.

### 3.2. System Requirements

#### 3.2.1 Verification
* 3.2.1.1. Verification system shall verify users' accounts based on their contribution on the platform.
* 3.2.1.2. The platform shall protect the art items by issuing copyrights on users' demand.
* 3.2.1.3. When an user wants to start auction, verification system shall verify art items as copyrighted artworks.

#### 3.2.2. Search Engine
* 3.2.2.1. The platform shall include a search engine to find other users, art items or discussion forums.
* 3.2.2.2. In discussion forums, text used in titles and the body of the entries shall be searchable semantically.
* 3.2.2.3. Users shall make semantic search which provides any semantically related context based on the provided semantic tags.
* 3.2.2.4. The search engine shall match the arts and artists with given tags.

#### 3.2.3. Recommendation
* 3.2.3.1. The platform shall include a recommendation system.
* 3.2.3.2. Art items that has same tags with users' favorite ones, shall be recommended to users.
* 3.2.3.3. For any user, followed users' followed users should be recommended to him/her.
* 3.2.3.4. When a physical event is organized, it should be recommended to all users have an appropriate geotag history.
* 3.2.3.5. Art items of followed users shall be recommended to the follower.
* 3.2.3.6. Exhibitions of followed users shall be recommended to the follower.

#### 3.2.4. Notification
* 3.2.4.1. When a user is followed by another user, the followed user shall be notified.
* 3.2.4.2. When level of a user is changed, the user should be notified.
* 3.2.4.3. When account of a user is verified, user shall be notified.
* 3.2.4.4. When a user adds a new art to the platform, user's followers should be notified.
* 3.2.4.5. When a user start an online exhibition, user's followers shall be notified.
* 3.2.4.6. When any user makes a comment about an art, owner of that art should be notified.
* 3.2.4.7. Users should be notified when one of their comments is liked.
* 3.2.4.8. When a physical exhibition is organized, all users have an appropriate geotag history should be notified.

#### 3.2.5. Payment
* 3.2.5.1. Payment system shall ask all credit card information before any trade if no credit card information is given or no card has already been saved. The information shall contain proper card number with 16 characters, expiration date and CVV.
* 3.2.5.2. Payment system shall support transactions from customers’ banking account to the sellers’ account.

#### 3.2.6. Database
* 3.2.6.1. The platform shall include an user DB to keep users' profile informations.
* 3.2.6.2. The platform shall include an art item DB to keep users' shared art items.
* 3.2.6.3. The platform shall keep users' payment information. 

## 4. Non-Functional Requirements

#### 4.1. Performance & Reliability
* 4.1.1. Any page should take less than 3 seconds to load, even though the results consist of photos or videos..
* 4.1.2. The server should have over 99.5% uptime, which means up to 7 minutes of downtime is acceptable in a single day.
* 4.1.3. The server is expected to be unavailable no longer than 3 minutes (shorter downtime periods with higher frequency is acceptable).
* 4.1.4. The server should be able to handle 500 concurrent visitors.
* 4.1.5. DoS response plan should be created, so the system can differentiate bots from actual users. Increased request frequency of any content should be investigated by DoS response plan, because the reason may be a tendency to the specific contents.

#### 4.2. Security
* 4.2.1. Any user input that is designed to attack the site shall be detected and prevented.
* 4.2.2. Emails should be verified through a verification email to make automated account creation harder. 
* 4.2.3. User data shall be kept safe from possible attacks via encryption algorithms such as AES-256. All of these data should be encrypted in the database.
* 4.2.4. User passwords shall contain at least one uppercase letter, one lowercase letter, and one number in order to make brute force algorithms harder to succeed.
* 4.2.5. User passwords shall contain at least eight characters.

#### 4.3. Portability
* 4.3.1. The program shall have an API for frontend applications to use.
* 4.3.2. There shall be a native Android application with the same functionalities as the website.
* 4.3.3. The mobile application should make design choices that makes mobile browsing easier.
* 4.3.4. The mobile applications is expected to be released on application stores, any additional requirements of these stores shall be satisfied.

#### 4.4. Ethical Issues and Legal Constraints
* 4.4.1. The rules defined by GDPR/KVKK shall be obeyed when dealing with personal data. Personal data includes:
  * 4.4.1.1 Personal information that the user provides as part of their profile
  * 4.4.1.2 Billing information that is used during payments
  * 4.4.1.3 User location data obtained from the user's geotag history
* 4.4.2. User preferences should be taken into account when displaying user data. Data to consider includes:
  * 4.4.2.1 Artworks shared by user
  * 4.4.2.2 Annotations created by user
  * 4.4.2.3 Comments posted by user
  * 4.4.2.4 Likes given by user
* 4.4.3. User data shall be kept private to others.
* 4.4.4. The platform shall respect copyright and licenses of included artwork.
* 4.4.5. The platform shall take action when a breach of copyright or license happens.
* 4.4.6. Unlawful content and hyperlinks to unethical or unlawful sites shall be removed.

#### 4.5. Implementation
* 4.5.1. Annotations shall comply with the W3C Web Annotation Data Model.
* 4.5.2. Annotations shall follow W3C standards.
* 4.5.3. Technologies that will be used for backend and frontend must be compatible. Designers shall select compatible frameworks for implementation.
* 4.5.4. Test and production environments are expected to be divided, so that the changes in the test environment does not affect customers.

***

## Appendix

### Appendix A: Glossary

<br>**1. Platform:** Online art gallery.
<br>**2. Users:** People who are already signed up to platform and have an account.
<br>**3. Guest users:** People who haven't signed up to platform yet. 
<br>**4. Profile:** Information about a person's life, work, interests, etc. on a social networking website.
<br>**5. Follow:** If you follow a particular person on this platform you choose to see everything that person shares on the platform.
<br>**6. Block:** If you block a particular person on this platform you choose not to see anything that person shares on the platform.
<br>**7. Exhibition:** An event at which art items are shown to the public.
<br>**8. Bid:** An offer of money.
<br>**9. Auction:** A public sale of art items, where users make higher and higher bids for each thing, until the art item is sold to the user who will pay most.
<br>**10. Semantic search:** A data searching technique in a which a search query aims to not only find keywords, but to determine the intent and contextual meaning of the the words a user is using for search.
<br>**11. AES-256:** A widely used encryption algorithm which is very fast, reliable and secure compared to the most of other encryption algorithms.
<br>**12. Brute force algorithm:** An algorithm to check all possible password possibilities, which is mostly used by hackers. The order of the trials of possible passwords vary a little between implementations. In order to check how long does a typical brute force algorithm to find your password, you can check out the tool in [security.org](https://www.security.org/how-secure-is-my-password/), see that "password" is not actually a good password.
<br>**13. Downtime/Uptime:** Percentage of the time period that the server or the system is not working or working properly, respectively. 10% downtime or 90% uptime means that the service is not working 16.8 hours in a week (168 hours).
<br>**14. DoS:** Abbreviation for Denial of Service. If the number of requests are higher than normal such that the system cannot work properly, some of the requests get denial of service error, which increases the downtime. One of the most common reasons of DoS error are DoS attacks by hackers via bots.
<br>**15. Encryption:** A change from a readable data to a masked data. This masked data must be decrypted to get the original readable data.
 