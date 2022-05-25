This the code: 

`global.environment = 'local' //global is node accessible global variables config

 var config = {}

 // config.auth_url = 'http://localhost:4000'
 config.auth_url = 'http://localhost:6700'
 
 config.cookie_domain = 'localhost'

 config.auth_url_internal = 'http://localhost:6700'
 config.stripe_public_key = 'pk_test_sQAMdoEMtL3aB9lMRRaDbBGW'
 
 config.static_pages = [
 ]

 // config.socket_url = 'http://enterprisetestold.xoxoday.com:8002/chef'
 config.socket_url = 'http://129.213.40.77:6703/'
 config.run_socket=1

 config.show_chatbot = {
 'xoxo':1
 }
 config.log = 1

 config.block_url_appcues = ['/login','/reset-password/','/home/security-settings'];
 
 config.lang_supported = ['en', 'hi', 'fr', 'ar']

 config.test_email = 'sai@sai.com'
 config.test_password = 'Prod@123'
 // config.test_email = 'ankit@pack.com'
 // config.test_password = 'Test@123'

 // config.port = 4002
 config.port = 6702
 config.fav_icon = ''
 
 config.sendbird_appid = "618B1A51-3913-45C0-AB21-BDA99AD80F37"

 config.stores_link = 'https://x100.xoxoday.com'

 config.hide_right_side = {
    "my_points" : true,
    "redeem_point_button":true,
    "account_statement" : true,
    "order_history" : true,
}

config.default_plan_id = 'plan_GprlTlHIrP1HVT'


config.group_index = 1
config.group_menu_id = 1

module.exports = config`