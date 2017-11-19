# Database Schema

<hr/>

## `users`

<table>
<thead>
<tr>
<th align="left">column name</th>
<th align="center">data type</th>
<th align="left">details</th>
</tr>
</thead>
<tbody>
<tr>
<td align="left"><code>id</code></td>
<td align="center">integer</td>
<td align="left">not null, primary key</td>
</tr>
<tr>
<td align="left"><code>username</code></td>
<td align="center">string</td>
<td align="left">not null, indexed</td>
</tr>
<tr>
<td align="left"><code>email</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>img_url</code></td>
<td align="center">string</td>
<td align="left">allow null</td>
</tr>
<tr>
<td align="left"><code>password_digest</code></td>
<td align="center">string</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>session_token</code></td>
<td align="center">string</td>
<td align="left">not null, indexed, unique</td>
</tr>
<tr>
<td align="left"><code>created_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>
<tr>
<td align="left"><code>updated_at</code></td>
<td align="center">datetime</td>
<td align="left">not null</td>
</tr>




</tbody>
</table>

## `restaurants `

| column name    | data type     | details  |
| ----------     | --------------|----------|
|   id           | integer       |not null, primary key|  
|   name         | string        | not null, api |
|   address      | string        |  not null, api|
|   city         | string        |  not null, api|
|   state        | string        |  not null, api|
| postal_code    | string        |  not null, api|
|country         | string        |  not null, api|
|price           | integer       | not null, api |
|image_url       | string        | not null, api |
| max_people     | integer       | not null, api |
| current_people | integer       | not null      |
| num_times_booked| integer      | not null, api |
| open_time_id   | integer       | not null, foreign key|
|close_time_id   | integer       | not null, foreign key|
| created_at     | datetime     | not null |
| updated_at    | datetime | not null |

## `slots`

| column name    | data type     | details  |
| ----------     | --------------|----------|
|   id           | integer       |not null, primary key|  
|  time          | integer      | not null             |
| created_at     | datetime     | not null |
| updated_at    | datetime | not null |


## `reservations `

| column name    | data type     | details  |
| ----------     | --------------|----------|
|   id           | integer       |not null, primary key|  
|   restaurant_id| integer      | not null, foreign key, indexed |
|   user_id     | integer       |  not null, foreign key, indexed|
|   head_count   | integer        |  not null|
|  date          | date          | not null |
| time_id        | integer      | not null |
| created_at     | datetime     | not null |
| updated_at    | datetime | not null |

## `reviews `

| column name    | data type     | details  |
| ----------     | --------------|----------|
|   id           | integer       |not null, primary key|  
|   restaurant_id| integer      | not null, foreign key |
|   author_id     | integer       |  not null, foreign key|
| body            | text          | not null              |
| rating          | integer        | not null      
| created_at     | datetime     | not null |
| updated_at    | datetime | not null |

## `favorites`

| column name    | data type     | details  |
| ----------     | --------------|----------|
|   id           | integer       |not null, primary key|  
|   restaurant_id| integer      | not null, foreign key |
|   user_id     | integer       |  not null, foreign key|
| created_at     | datetime     | not null |
| updated_at    | datetime | not null |

Bonus feature: Avoid collisons when reserving