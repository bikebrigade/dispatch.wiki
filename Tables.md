 # Tasks                                                                                      
 |       Column         |              Type              | Collation | Nullable |                                   Default                                   | Storage  | Stats target | Description
-----------------------|--------------------------------|-----------|----------|-----------------------------------------------------------------------------|----------|--------------|-------------
 id                    | bigint                         |           | not null | nextval('tasks_id_seq'::regclass)                                           | plain    |              |
 submitted_on          | timestamp(0) without time zone |           |          |                                                                             | plain    |              |
 organization_name     | character varying(255)         |           |          |                                                                             | extended |              |
 contact_name          | character varying(255)         |           |          |                                                                             | extended |              |
 contact_email         | character varying(255)         |           |          |                                                                             | extended |              |
 contact_phone         | character varying(255)         |           |          |                                                                             | extended |              |
 request_type          | character varying(255)         |           |          |                                                                             | extended |              |
 other_items           | character varying(255)         |           |          |                                                                             | extended |              |
 size                  | integer                        |           |          |                                                                             | plain    |              |
 delivery_date         | date                           |           |          |                                                                             | plain    |              |
 delivery_window       | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_organization  | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_name          | character varying(255)         |           |          |
           | extended |              |
 dropoff_email         | character varying(255)         |           |          |
           | extended |              |
 dropoff_address       | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_address2      | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_city          | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_province      | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_postal        | character varying(255)         |           |          |                                                                             | extended |              |
 dropoff_location      | geography                      |           |          |                                                                             | main     |              |
 rider_notes           | text                           |           |          |                                                                             | extended |              |
 delivery_status_notes | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_address        | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_address2       | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_city           | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_province       | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_postal         | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_country        | character varying(255)         |           |          |                                                                             | extended |              |
 pickup_location       | geography                      |           |          |                                                                             | main     |              |
 inserted_at           | timestamp without time zone    |           | not null |                                                                             | plain    |              |
 updated_at            | timestamp without time zone    |           | not null |                                                                             | plain    |              |
 onfleet_pickup_id     | character varying(255)         |           |          |                                                                             | extended |              |
 onfleet_dropoff_id    | character varying(255)         |           |          |                                                                             | extended |              |
 delivery_distance     | integer                        |           |          | generated always as (st_distance(pickup_location, dropoff_location)) stored | plain    |              |
 dropoff_phone         | character varying(255)         |           |          |                                                                             | extended |              |
 assigned_rider_id     | bigint                         |           |          |                                                                             | plain    |              |
 delivery_status       | character varying(255)         |           |          |                                                                             | extended |              |
 organization_partner  | character varying(255)         |           |          |                                                                             | extended |              |
 campaign_id           | bigint                         |           |          |                                                                             | plain    |              |
Indexes:
    "tasks_pkey" PRIMARY KEY, btree (id)
    "tasks_assigned_rider_id_index" btree (assigned_rider_id)
    "tasks_campaign_id_index" btree (campaign_id)
Foreign-key constraints:
    "tasks_assigned_rider_id_fkey" FOREIGN KEY (assigned_rider_id) REFERENCES riders(id)
    "tasks_campaign_id_fkey" FOREIGN KEY (campaign_id) REFERENCES campaigns(id) ON DELETE CASCADE
Referenced by:
    TABLE "tasks_items" CONSTRAINT "tasks_items_task_id_fkey" FOREIGN KEY (task_id) REFERENCES tasks(id) ON DELETE CASCADE
Access method: heap