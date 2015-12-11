create database myCinema;
 
use myCinema;
 
 
 
CREATE TABLE cinema (                              //影院
 
    cinema_name VARCHAR(40) NOT NULL,             //影院名
    district VARCHAR(20) NOT NULL,                   //所在行政区
    road VARCHAR(20) NOT NULL,                     //街道
    busStation VARCHAR(20) NOT NULL,                //公交站
    phone VARCHAR(50) NOT NULL,                   //联系电话
    businessHoursBegin TIME NOT NULL,               //营业时间起止
    businessHoursEnd TIME NOT NULL,
    estimate NUMERIC(2 , 1 ) CHECK (estimate > 0 AND estimate < 10),         //评分（0~10）    
    PRIMARY KEY (cinema_name)
);             //关于wwz提到的地址问题，根据pdf中的要求用行政区+街道+公交站表示
 
drop table if exists room;                             //放映厅
 
CREATE TABLE room (
 
    room_no INT(10) NOT NULL,                      //放映厅编号
    seatx_max INT(10) NOT NULL,                     //座位分布 行和列最大值
    seaty_max INT(10) NOT NULL,
    PRIMARY KEY (room_no)
);                                                    //假设座位的情况为方形

 
drop table if exists room_of_cinema; 
CREATE TABLE room_of_cinema (                          //影院对应放映厅的情况
 
    cinema_name VARCHAR(40) NOT NULL,                  //影院名
    room_no INT(10) NOT NULL,                           //放映厅编号
    PRIMARY KEY (cinema_name , room_no),                 
    constraint cinema_name1 FOREIGN KEY (cinema_name)
        REFERENCES cinema (cinema_name)
        on delete cascade,
    constraint room_no1 foreign key (room_no)
        REFERENCES room(room_no)
        on delete cascade
);
 
drop table if exists movie;
CREATE TABLE movie (                                    //电影
 
    movie_id INT(30) NOT NULL,                           //电影编号
    movie_name VARCHAR(40) NOT NULL,                   //电影名
    show_date DATE NOT NULL,                            //上映日期
    show_time TIME NOT NULL,                             //上映时间
    runtime INT(20) NOT NULL,                    //播放时长，例如“150”表示150min
    director VARCHAR(40) NOT NULL,                     //导演
    actors VARCHAR(40) NOT NULL,                  //演员
    movie_type VARCHAR(40) CHECK (movie_type IN ('literary' , 'horror',
        'action',
        'comedy',
        'pornographic',
        'thriller')),                //电影类型：文艺，恐怖，动作，喜剧，色情，悬疑

    movie_language VARCHAR(20) CHECK (movie_language IN ('Chinese' , 'English')), //语言
    price NUMERIC(4 , 2 ) NOT NULL,    //票价            
    PRIMARY KEY (movie_id)
);

drop table if exists movies_of_cinema;                //影院上映的影片
 
create table movies_of_cinema
 
(
	cinema_name VARCHAR(40) NOT NULL,
    movie_id INT(30) NOT NULL,
    primary key(cinema_name, movie_id)
);

drop table if exists userAccount;                  //用户
CREATE TABLE userAccount (            
        
    user_email VARCHAR(40) NOT NULL,              //用户email
    user_name VARCHAR(40) NOT NULL,               //姓名
    user_password VARCHAR(30) NOT NULL,          //密码
    user_phone VARCHAR(20) NOT NULL,              //电话号码
    user_permissions VARCHAR(15) CHECK (user_permissions IN ('admin' , 'normal')),  //权限
    PRIMARY KEY (user_email)
);

drop table if exists ticket;                        //电影票
 
CREATE TABLE ticket (
 
    ticket_id INT(30) NOT NULL,                  //电影票编号
    movie_id INT(30) NOT NULL,                       //影片编号
    cinema_name VARCHAR(40) NOT NULL,             // 影院名
    show_date DATE NOT NULL,                         //日期，时间
    show_time TIME NOT NULL,
    room_no INT(10) NOT NULL,                         //放映厅编号
    seatx INT(10) NOT NULL,                                    //座位号坐标
    seaty INT(10) NOT NULL,
    PRIMARY KEY (ticket_id),
    constraint movie_id1 FOREIGN KEY (movie_id)
        REFERENCES movie(movie_id),
    FOREIGN KEY (cinema_name , room_no)
        REFERENCES room_of_cinema(cinema_name, room_no)
);

drop table if exists movieShow;                //影院与电影放映的关系
 
CREATE TABLE movieShow ( 
 
    cinema_name VARCHAR(40) NOT NULL,
    movie_id INT(30) NOT NULL,
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    room_no INT(10) NOT NULL,
    price NUMERIC(4 , 2 ) NOT NULL,
    PRIMARY KEY (cinema_name , movie_id , show_date , show_time , room_no),
    constraint cinema_name2 FOREIGN KEY (cinema_name)
        REFERENCES cinema(cinema_name),
    constraint movie_id2 FOREIGN KEY (movie_id)
        REFERENCES movie(movie_id),
    constraint roon_no2 FOREIGN KEY (room_no)
        REFERENCES room(room_no)
);
 
 drop table if exists sellTickets;                //售票情况：对应某个影院某个影片某个放映厅对应时间的座位情况
 
CREATE TABLE sellTickets (
 
    ticket_id INT(30) NOT NULL,
    cinema_name VARCHAR(40) NOT NULL,
    movie_id INT(30) NOT NULL,
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    room_no INT(10) NOT NULL,
    seatx INT(10) NOT NULL,
    seaty INT(10) NOT NULL,
    PRIMARY KEY (ticket_id , cinema_name , movie_id)
   
);
 
