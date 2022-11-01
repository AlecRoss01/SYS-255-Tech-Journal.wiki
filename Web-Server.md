* https://learn.saylor.org/mod/book/view.php?id=29908&chapterid=5632
* to allow traffic through the firewall there are a couple of methods, the one I used is from the link above which allows traffic through the firewall on ports 80 and 443
* similar to dhcp, the HTTP apache web server is also a daemon, which means it is managed through systemctl
* however unlike dhcp it is not within the etc folder that most of the edits are made, instead in order to change the webpage you must go to /var/www/html, and stick some sort of html or php file in there. Remember to restart httpd afterwards
