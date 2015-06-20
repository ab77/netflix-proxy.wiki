I tried posting on your blog, but for some reason i can't.
I wanted to let the commenters know I got it working on a `Samsung's SmartTV` by adding to the overrides:

`zone "samsung.com." {
	type master;
	file "/etc/named/db.override";
};`

`zone "samsungcloudsolution.net." {
	type master;
	file "/etc/named/db.override";
};`

Cheers and thanks!
