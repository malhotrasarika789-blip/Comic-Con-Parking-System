title Comic-Con Parking System
vehicle_category [icon: tag, color: purple] {
  category_id serial pk
  category_name string
  description string
}

vehicle [icon: truck, color: purple] {
  vehicle_id int pk
  license_plate string
  owner_name string
  owner_contact string
  category_id serial fk
}

access_category [icon: shield, color: blue] {
  access_category_id int pk
  access_name string
  description string
  }

parking_zone [icon: map, color: green] {
  zone_id int pk
  zone_name string
  zone_code string
  description string
}

parking_level [icon: layers, color: green] {
  level_id int pk
  zone_id int fk
  level_name string
  level_number int
}

parking_spot [icon: map-pin, color: green] {
  spot_id int pk
  level_id int fk
  vehicle_category_id int fk
  access_category_id int fk
  spot_code string
  status string
  is_reserved boolean
  is_ev_charging boolean
}

parking_session [icon: clock, color: orange] {
  session_id int pk
  vehicle_id int fk
  spot_id int fk
  entry_time datetime
  exit_time datetime
  total_minutes int
  session_status string
}

parking_ticket [icon: file-text, color: orange] {
  ticket_id int pk
  session_id int fk
  ticket_number string
  issued_at datetime
  barcode string
}

payment [icon: credit-card, color: red] {
  payment_id int pk
  session_id int fk
  amount_charged decimal
  payment_method string
  payment_status string
  paid_at datetime
}

pricing_rule [icon: dollar-sign, color: red] {
  rule_id int pk
  vehicle_category_id int fk
  rate_per_hour decimal
  flat_rate decimal
  rule_type string
  is_active boolean
}

vehicle_category.category_id < vehicle.category_id
vehicle.vehicle_id < parking_session.vehicle_id
parking_zone.zone_id < parking_level.zone_id
parking_level.level_id < parking_spot.level_id
vehicle_category.category_id < parking_spot.vehicle_category_id
access_category.access_category_id < parking_spot.access_category_id
parking_spot.spot_id < parking_session.spot_id
parking_session.session_id - parking_ticket.session_id
parking_session.session_id < payment.session_id
vehicle_category.category_id < pricing_rule.vehicle_category_id