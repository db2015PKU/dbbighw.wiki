create database MyCinema;

create table cinema
 
	(cinema_name	varchar(40) not null,              //影院名
    district	varchar(20) not null,                      //行政区名	
    road	varchar(20) not null,                          //街道
    busStation	varchar(20) not null, 		           //公交站
    phone	varchar(50) not null,			           //联系方式
    businessHours time not null,                        //营业时间
    estimate numeric(2,1) check(estimate > 0 and estimate < 10),      //评分
    movie_name		varchar(40),                          //近期上映的电影
    room		varchar(10),                               //放映厅
    primary key(cinema_name));
    
create table movie   
         
	(movie_name		varchar(40) not null,                  //电影名
    show_date		date not null,                        //放映日期
    show_time		time not null,                        //放映时间
    runtime			varchar(20) not null,                   //时长 例如120min
    director		varchar(40),                            //导演
    actors          varchar(40),                                    //主演
    movie_type	    varchar(40) check(movie_type in ("literary","horror","action","comedy","pornographic","thriller")),   //电影类型：文艺，恐怖，动作，喜剧，色情，悬疑
	movie_language		varchar(20) check(movie_language in ("Chinese","English")),
    price			numeric(4,2) not null,     //票价，暂时设定都是百元以内
    /*room			varchar(10),*/
    tickets_left    int,                          //余票
    primary key(movie_name),
    foreign key(room) references cinema
					on delete set null);
                    
create table userAccount
 
	(user_id		varchar(30) not null,                 //用户id
    user_name		varchar(30) not null,                     //用户真是姓名
    user_password 		varchar(30) not null,                //密码
    user_phone      varchar(20),                                  //用户手机号
    user_permissions	varchar(15) check (user_permissions in("admin","normal")), //权限
    primary key(user_id));
    
create table ticket
 
	(ticket_id		varchar(20) not null,                 //电影票编号
	movie_name		varchar(40) not null,                //电影名
    cinema_name     varchar(40) not null,              //所在电影院
    show_date		date not null,
    show_time		time not null,
    room			varchar(2) not null,
    seatno			int(3) not null,                   //座位号
    primary key(ticket_id),
    foreign key(movie_name) references movie
					on delete cascade,
	foreign key(cinema_name) references cinema
					on delete cascade,
    foreign key(room) references cinema
					on delete set null
    );

create table movieShow          //影院与电影放映的关系
 
	(cinema_name 	varchar(40) not null,
    show_date		date not null,
    show_time		time not null,
    room			varchar(2) not null,
    price			numeric(4,2) not null,
    primary key(cinema, show_date, show_time, room, price),
    foreign key(cinema_name,room) references cinema
					on delete cascade,
    foreign key(show_date, show_time, price) references movie
					on delete cascade);
 
 create table sellTickets          //购票，用户与电影票的关系
 
	(ticket_id		varchar(20) not null,
    movie_name		varchar(40) not null,
    show_date		date not null,
    show_time		time not null,
    room			varchar(2) not null,
    seatno			int(3) not null,
    primary key(ticket_id),
    foreign key(ticket_id, seatno) references ticket
					on delete cascade,
	foreign key(room) references cinema
					on delete cascade);
 
