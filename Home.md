### So how this came about?
I had a Wordpress plugin called [co-authors plus](https://wordpress.org/plugins/co-authors-plus/) installed on my site and wanted to list each contributors in a list. So I modified a piece of code to suit my needs which links each contributors to their own BuddyPress profile page similarly to how WordPress plugin authors work. 

Original code:
`<?php global $post;
$author_id=$post->post_author;
foreach( get_coauthors(',') as $coauthor ): ?><a href="<?php echo home_url( '/members/' . $coauthor->user_nicename  . '/posts/' ); ?>"><?php echo $coauthor->display_name; ?></a><?php endforeach; ?>`

The original code works fine, because I wrap div with CSS style inside each author. But ever since I updated the template, I was looking for a way to separate each contributors using comma.

After doing a bit of research, I found [http://www.orochilabs.com/2015/03/display-a-comma-separated-list-of-categories-for-a-post-in-wordpress/](this) from Orochi Labs which separate category outside of a loop.

So I took the code and modified to suit my need and I'm sharing with all of you guys.





