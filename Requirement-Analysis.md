## Glossary
<br>**AES-256:** A widely used encryption algorithm which is very fast, reliable and secure compared to the most of other encryption algorithms.
<br>**Brute force algorithm:** An algorithm to check all possible password possibilities, which is mostly used by hackers. The order of the trials of possible passwords vary a little between implementations. In order to check how long does a typical brute force algorithm to find your password, you can check out the tool in [security.org](https://www.security.org/how-secure-is-my-password/), see that "password" is not actually a good password.
<br>**Downtime/Uptime:** Percentage of the time period that the server or the system is not working or working properly, respectively. 10% downtime or 90% uptime means that the service is not working 16.8 hours in a week (168 hours).
<br>**DoS:** Abbreviation for Denial of Service. If the number of requests are higher than normal such that the system cannot work properly, some of the requests get denial of service error, which increases the downtime. One of the most common reasons of DoS error are DoS attacks by hackers via bots.
<br>**Encryption:** A change from a readable data to a masked data. This masked data must be decrypted to get the original readable data.
<br>**Geotag:**  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  
<br>**6. item:** description  

***

## Project Requirements

### 1. Functional Requirements

#### 1.1. User Requirements

##### 1.1.1. Guests and Registration
* Users shall be able to sign up to the application with their name(first and last name), their email account, a username and password.
* Users shall be able to sign up with their google accounts or link their account to their google accounts later.
* Users shall be able to delete their accounts.
* Guests shall have visual access to user's profiles, art items, comments and discussions but not be able to interact with the application otherwise.

##### 1.1.2. Login
* Users shall be able to log in with their email/username and their password.
* Users shall be able to change their username and passwords later after logging in.
* Users shall be able to log out.
* Users shall be able to change their password if they are logged out. In this case, a confirmation mail will go to their email boxes.

##### 1.1.3. User Follow & Rating
* Users shall be able to follow other accounts and shall be able to be followed themselves.
* Users will have a popularity metric. They should be able to choose to have this visible on their profile as well.
* Users shall be able to get verified.
* Users shall be able to notify their followers about their physical exhibitions.

##### 1.1.4. Permissions in Projects
* Users should be able to comment on other users' art items.
* Users shall be able to request and receive a copyright for their art items.
* Users shall be able to have a repository for their favorite art items.
* Users shall be able to add their or others' art items to their own favorite art items repository.

##### 1.1.5. Profile Management
* Users should be able to upload art items.
* Users shall be able to have profiles.
* Users shall be able to add information to their profiles such as a profile picture, description, age, location etc. If user has art items, these should be visible on their profiles. Users should be able to choose to omit any of these information.
* Users shall be able to sell their own art items via a bidding system.

##### 1.1.6. Search
* Users should be able to perform semantic search on the website.
* Users should be able to pick a category for their search(art item, art exhibit, account or all) and get the results starting from the most relevant.
* Users should be able to annotate text or images.

#### 1.2. System Requirements

##### 1.2.1. System
* The system shall enable a payment system which enables users to sell their works or to buy from other users.
* The system shall have a search engine which has specific properties given in the 1.2.2.
* The system shall have a verification mechanism that enables artists to prove their real identity.

##### 1.2.2. Search Engine
* In discussion forums, text used in titles and the body of the entries shall be searchable semantically.
* Users shall make semantic search which provides any semantically related context based on the provided semantic tags.
* The search engine shall match the arts and artists with given tags.

##### 1.2.3. Recommendation
* User's arts should be recommended to it's followers.
* User's events should be recommended to it's followers.
* When a physical event is organized, it should be recommended to all users have an appropriate geotag history.
* The most liked arts that have the same tags as users some other likes, should be recommended.

##### 1.2.4. Notification
* When a user is followed by another user, the followed user should be notified.
* When level of a user is changed (level of users change by their interaction with the platform and popularity), the user should be notified
* When account of a user is verified, user should be notified.
* When a user adds a new art to the platform or open an exhibition (either online or physical), all of the user's followers should be notified.
* When any user makes a comment about an art, owner of that art should be notified.
* Users should be notified when one of their comments is liked.
* When a physical event is organized, all users have an appropriate geotag history should be notified (as a special part of recommendation)

##### 1.2.5. Project/Issue Management System
* 1.2.5.1. item
* 1.2.5.1. item
* 1.2.5.1. item
* 1.2.5.1. item

##### 1.2.6. Profile Page
* 1.2.6.1. item
* 1.2.6.1. item
* 1.2.6.1. item
* 1.2.6.1. item

### 2. Non-Functional Requirements

#### 2.1. Performance & Reliability
* 2.1.1. Any page should take less than 3 seconds to load, even though the results consist of photos or videos..
* 2.1.2. The server should have over 99.5% uptime, which means up to 7 minutes of downtime is acceptable in a single day.
* 2.1.3. The server is expected to be unavailable no longer than 3 minutes (shorter downtime periods with higher frequency is acceptable).
* 2.1.4. The server should be able to handle 500 concurrent visitors.
* 2.1.5. DoS response plan should be created, so the system can differentiate bots from actual users. Increased request frequency of any content should be investigated by DoS response plan, because the reason may be a tendency to the specific contents.

#### 2.2. Security
* 2.2.1. Any user input that is designed to attack the site shall be detected and prevented. Input to check includes:
* 2.2.2. Emails should be verified through a verification email to make automated account creation harder. 
* 2.2.3. User data shall be kept safe from possible attacks via encryption algorithms such as AES-256. All of these data should be encrypted in the database.
* 2.2.4. User passwords shall contain at least one uppercase letter, one lowercase letter, and one number in order to make brute force algorithms harder to succeed.
* 2.2.5. User passwords shall contain at least eight characters.

#### 2.3. Portability
* 2.3.1. The program shall have an API for frontend applications to use.
* 2.3.2. There shall be a native Android application with the same functionalities as the website.
* 2.3.3. The mobile application should make design choices that makes mobile browsing easier.
* 2.3.4. The mobile applications is expected to be released on application stores, any additional requirements of these stores shall be satisfied.

#### 2.4. Ethical Issues and Legal Constraints
* 2.4.1. The rules defined by GDPR/KVKK shall be obeyed when dealing with personal data. Personal data includes:
  * 2.4.1.1 Personal information that the user provides as part of their profile
  * 2.4.1.2 Billing information that is used during payments
  * 2.4.1.3 User location data obtained from the user's geotag history
* 2.4.2. User preferences should be taken into account when displaying user data. Data to consider includes:
  * 2.4.2.1 Any contribution to the forums including artworks, annotations, comments and likes
  * 2.4.2.2 User activity that is stored to personalize later recommendations
* 2.4.3. User data shall be kept private to others.
* 2.4.4. The platform shall respect copyright and licenses of included artwork.
* 2.4.5. The platform shall take action when a breach of copyright or license happens.
* 2.4.6. Unlawful content and hyperlinks to unethical or unlawful sites shall be removed.

#### 2.5. Implementation
* 2.5.1. Annotations shall comply with the W3C Web Annotation Data Model.
* 2.5.2. Annotations shall follow W3C standards.
* 2.5.3. Technologies that will be used for backend and frontend must be compatible. Designers shall select compatible frameworks for implementation.
* 2.5.4. Test and production environments are expected to be divided, so that the changes in the test environment does not affect customers.

***

### References
* "IEEE Guide for Software Requirements Specifications," in IEEE Std 830-1984 , vol., no., pp.1-26, 10 Feb. 1984, doi: 10.1109/IEEESTD.1984.119205.
* reference