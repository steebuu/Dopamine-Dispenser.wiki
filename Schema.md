# Database Schema

## Users
|Column   |Data Type   |Details   |
|---|---|---|
|id   |integer   |not null, primary key   |
|username   |string   |not null, unique, indexed   |
|email   |string   |not null, unique   |
|password_digest   |string   |not null   |
|session_token   |string   |not null, indexed, unique   |
|bio   |text   |not null   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

## Images
|column name   |data type   |details   |
|---|---|---|
|id   |integer   |not null, primary key   |
|caption   |text   |not null   |
|user_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

## Likes
|column name   |data type   |details   |
|---|---|---|
|id   |integer   |not null, primary key   |
|image_id   |integer  |not null, indexed, foreign key   |
|liker_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

## Comments
|column name   |data type   |details   |
|---|---|---|
|id   |integer   |not null, primary key   |
|image_id   |integer  |not null, indexed, foreign key   |
|commenter_id   |integer   |not null, indexed, foreign key   |
|body  |text   |not null   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |

## Followers
|column name   |data type   |details   |
|---|---|---|
|id   |integer   |not null, primary key   |
|follower_id  |integer  |not null, indexed, foreign key   |
|followed_id   |integer   |not null, indexed, foreign key   |
|created_at   |datetime   |not null   |
|updated_at   |datetime   |not null   |