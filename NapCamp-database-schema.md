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
  <td>bookstart
  <td>date
  <td>not null
  <tr>
  <td>bookend
  <td>date
  <td>not null
  <tr>
  <td>isCompleted
  <td>boolean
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
  <td>location
  <td>string
  <td>not null
  <tr>
  <td>category
  <td>string
  <td>
  <tr>
  <td>price-range
  <td>integer
  <td>not null
  <tr>
  <td>imageUrl
  <td>string
  <td>not null
  <tr>
  <td>bookId
  <td>int
  <td>references BookingsId
  <tr>
  <td>created_at
  <td>timestamp
  <td>
  <tr>
  <td>updated_at
  <td>timestamp
  <td>
</table>

# Reviews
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
  <td>content
  <td>string
  <td>not null
  <tr>
  <td>spotId
  <td>int
  <td>not null, references spots.id
  <tr>
  <td>userId
  <td>int
  <td>not null, references users.id
  <tr>
  <td>created_at
  <td>timestamp
  <td>
  <tr>
  <td>updated_at
  <td>timestamp
  <td>
</table>