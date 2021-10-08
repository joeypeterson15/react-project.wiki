# Users
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>email
  <td>varchar
  <td>not null, unique
  <tr>
  <td>hashedPassword
  <td>stringBinary
  <td>not null
  <tr>
  <td>firstName
  <td>string
  <td>not null
  <tr>
  <td>lastName
  <td>string
  <td>not null
  <tr>
  <td>userName
  <td>string
  <td>not null, unique
  <tr>
  <td>created_at
  <td>timestamp
  <td>
</table>

# Bookings
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>name
  <td>string
  <td>not null
  <tr>
  <td>userId
  <td>integer
  <td>not null, references users
  <tr>
  <td>created_at
  <td>timestamp
  <td>
  <tr>
  <td>updated_at
  <td>timestamp
  <td>
</table>

# Spots
<table>
<thead>
  <th>Column Name
  <th>Data Types
  <th>Details

<tbody>
  <tr>
  <td>id
  <td>int
  <td>not null, primary key
  <tr>
  <td>taskContent
  <td>string
  <td>not null
  <tr>
  <td>due
  <td>datetime
  <td>
  <tr>
  <td>listId
  <td>integer
  <td>not null, references lists
  <tr>
  <td>completed
  <td>boolean
  <td>not null
  <tr>
  <td>isDeleted
  <td>boolean
  <td>not null
  <tr>
  <td>created_at
  <td>timestamp
  <td>
  <tr>
  <td>updated_at
  <td>timestamp
  <td>
</table>