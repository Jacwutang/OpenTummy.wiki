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
|   name         | string        | not null         |
|   address      | string        |  not null         |
|   city         | string        |  not null         |
|   state        | string        |  not null         |
| postal_code    | string        |  not null         |
|country         | string        |  not null         |
|price           | integer       | not null |
|image_url       | string        |          |
| max_people     | integer       | not null |
