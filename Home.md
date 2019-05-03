Welcome to the Blogz wiki!

the project goal for Blogz is to create, style, and implement a blog content website. 

initial viewers of the site are directed to the index of authors (users).

they may select the hyperlinked author name to view that particular author's posts. 

a nav bar allows them to switch to the community blog posts page, as well as, sign up for a registered user account, or login for returning users. 

all data for accounts is remotely stored remotely in a myPHPadmin db, that the application handles, and queries for content additions (templates use jinja to insert data, i.e. username, blog title, blog body, entry date, and entry number in relation to entries to the community blog). 

after signing up, users are directed to create a blog post if they so choose. using the nav bar buttons they may navigate elsewhere. 

upon posting they are redirected to that post's unique blog page (id_blog.html). using the nav bar buttons they may navigate elsewhere; hyperlinked authors' names lead to a list of that author's posts. they may also logout and be redirected to the community blog post page (/blog). 

if not signed in, viewers who attempt to post a blog will be redirected to the login page. login page has link to sign up page as well. 

author: tim mcandrew