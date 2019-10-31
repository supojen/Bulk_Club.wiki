## There are four entry class 

### class Member
        int     m_id;
        QString m_name;
        QString m_type;
        QDate   m_date;
        float   m_spent;
        float   m_rebate;
### class Record
        int     m_id;
        int     m_member_id;
        QDate   m_date;
        QString m_item;
        int     m_quantity;
### class Admin
        QString m_username;
        QString m_password;
        int     m_rank;
### class Commodity
        QString m_item;
        float   m_price;