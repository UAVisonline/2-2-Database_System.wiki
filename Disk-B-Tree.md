> 기존 B+Tree 코드를 작성하는데 있어서 Amittai Aviram가 작성한 교육 목적의 B+ Tree Implementation code를 기반으로 참고하였습니다. 

# B+Tree를 Disk File로 저장하는데 사용되는 구조체(Page, record, table)
(1) B+Tree를 Disk File형태로 기록하며, 읽고 쓰는데 불편하지 않도록 Tree 내 node 및 이를 참조하는데 사용되는 구조체는 모두 같은 크기(4KB)의 page로 저장해서 Disk에 기록한다.   
(2) Page는 특별한 page인 Header page(B+Tree 참조 및 새로운 page 생성에 있어서 사용), 그 외 B+Tree를 구성하는 것이 가능한 Free page로 크게 나눌 수 있다.
(3) Disk에 기록되는 Database B+Tree는 첫번째 page가 Header page이다. Header page는 3개의 멤버변수를 가지고 있으며, 이는 각각 다음 Free page 번호를 저장하는 next_free_page, B+Tree의 root page 번호를 저장하는 root_page, 현재 파일크기로 사용할 수 있는 전체 page를 알려주는 Num_of_page이다.   
(4) Free page는 다음 free page 번호를 기록하는 next_free_page_number 멤버변수를 가지고 있으며, 이는 page_to_leaf, page_to_internal 함수를 통해 다른 page로 변환이 가능하다.   
(5) B+Tree의 실제 data record를 기록하는 Leaf Page는 128byte 크기 부속 멤버변수와 31개의 record를 가지고 있다. 각 멤버변수는 부모 page 번호를 기록하는 parent_page_num, 해당 page가 Leaf_page인지 판별하는데 사용하는 Is_Leaf, 현재 사용중인 record 숫자를 기록하는 Number_of_Keys, 우측 형제 page 번호를 기록하는 right_sibling_number, dummy 변수로 이루어진다.    
(6) B+Tree의 Leaf Page외 page들은 Internal page로 기록하며, 1개의 page당 최대 249개의 page를 기록하며 이 중 248개 page 정보는 Leaf page의 record를 기록하는 공간에 저장하며, 나머지 page 및 부속 멤버변수를 128byte 크기로 저장한다. Internal Page의 부속 멤버변수는 Leaf page 멤버변수에서 right_sibling_number를 자신의 자식 page 중 가장 좌측 page를 기록하는 one_more_page_number로 변경되는 것 외에는 변경사항이 존재하지 않는다.   
(7) Leaf page, Internal Page는 leaf_to_page, internal_to_page 함수를 통해 free page로 변환된다.   
(8) Leaf page에서 record는 record 구조체에 기록되며(Key:int + value:char[120]), Internal page에서 one_more_page_number를 제외한 타 page 정보는 key_pointer 구조체에 기록된다.(key:int + page_num:unsigned int)
(9) 프로그램에서 사용할 Disk B+Tree는 table_node라는 구조체를 이용해 정보를 불러오며, 프로그램은 1번에 1개의 B+Tree만 사용할 수 있다. 그 대신 B+Tree를 전환하는 것은 가능하며 이를 위해 table_node 구조체는 개개인의 table_id, 자신이 연 Disk B+Tree 이름을 기록하는 table_name, table_node를 전환할 때 이를 Linked list 형태로 기록하는데 사용하는 next변수가 멤버변수로 존재한다.

# B+Tree 내 데이터 삽입, 삭제
