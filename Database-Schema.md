# Database Schema
### users

### posts
`user_id` references `users.id`
### post_images
`post_id` references `posts.id`
### comments
`user_id` references `users.id`
`post_id` references `posts.id`
### products
`user_id` references `users.id`
### product_images
`product_id` references `products.id`
### friends
`user_id` references `users.id`
`followed_user_id` references `users.id`

![](https://media.discordapp.net/attachments/1113249761743618210/1113582354842271816/Screenshot_2023-05-31_at_5.22.25_PM.jpg?width=1794&height=970)