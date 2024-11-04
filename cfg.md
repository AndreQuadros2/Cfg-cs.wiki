
clear

//hud
r_fullscreen_gamma "3" // brilho geral da tela
hud_scaling "1" // tamanho da HUD
hud_showtargetid "1" // indicação do ID do inimigo na tela
cl_color "0" // sua cor no lobby
cl_hud_color "8" // cor da HUD 
cl_allow_animated_avatars "0" // desabilita avatares animados
cl_showloadout "9" // mostra sempre os equipamentos
cl_radar_square_with_scoreboard "0" // radar não fica quadrado com o TAB
r_show_build_info "0" // tira a mensagem da build atual do jogo
fps_max "0" // limite de FPS

//radar
cl_hud_radar_scale "1.30" // tamanho do radar em relação a HUD
cl_radar_scale "0.4" // escala do radar interno
cl_radar_always_centered "0" // radar descentralizado
cl_radar_rotate "1" // rotaciona do radar

//viewmodel
viewmodel_presetpos "3" // viewmodel clássico
viewmodel_fov "68" // FOV do viewmodel
viewmodel_offset_x "2.5" // posição X do viewmodel
viewmodel_offset_y "0" // posição Y do viewmodel 
viewmodel_offset_z "-1.5" // posição Z do viewmodel

//mouse
sensitivity "1.5" // sensibilidade no jogo
zoom_sensitivity_ratio "1.0" // sensibilidade do zoom da AWP
cl_sniper_delay_unscope "0" // tira delay pro unscope
cl_sniper_auto_rezoom "1" // da zoom novamente depois do tiro

//outros
con_enable "true" // habilita console
mm_dedicated_search_maxping "25" // busca servidores com até esse ping
ui_steam_overlay_notification_position "bottomright" // local da notificação steam
engine_low_latency_sleep_after_client_tick "1" // pode ajudar na consistência do frametime
r_player_visibility_mode "1" // constraste dos jogadores desativado
cl_use_opens_buy_menu "0" // não abre o menu de compra com a tecla E
cl_teamid_overhead_mode "2" // setas e info na cabeça do seu time
cl_teamid_overhead_colors_show "1" // cores na cabeça do seu time
cl_teammate_colors_show "1" // cores do time no radar
cl_dm_buyrandomweapons "0" // não te dá armas aleatórias no DM
cl_join_advertise "2" // deixa amigos entrarem nos seus servidores
cl_scoreboard_mouse_enable_binding "+attack2" // habilita o mouse2 na tabela de score
cl_silencer_mode "0" // não retira silenciador por acidente
spec_show_xray "1" // raio x no spec
battery_saver "0" // sem economia de energia
joystick "0" // desabilita joystick

//binds
bind "`" "toggleconsole" // abrir console com a tecla '
bind "p" "toggle voice_modenable" // ligar ou desligar voz dos players
bind "CapsLock" "+voicerecord" // tecla para microfone push to talk
bind "RIGHTARROW" "toggle cl_showfps" // liga ou desliga o contador de FPS
bind "UPARROW" "toggle viewmodel_presetpos 3 1" // altera entre o viewmodel classic e desktop

//movimentação
bind "w" "+forward;clear" // andar pra frente
bind "s" "+back;clear" // andar pra trás 
bind "a" "+left;clear" // andar pra esquerda 
bind "d" "+right;clear" // andar pra direita
bind "ctrl" "+duck;clear" // agaixar
bind "shift" "+sprint;clear" // walk
bind "mwheeldown" "+jump;clear" // scroll do mouse pra baixo pula
bind "mwheelup" "+jump;clear" // scroll do mouse pra cima pula
bind "" "+jump;clear" // espaço também pula
bind "Alt" "toggle cl_righthand 0 1" // trocar a arma de mao

//jumpthrow
alias "+jumpaction" "+jump;" // função para pular
alias "+throwaction" "-attack; -attack2" // função para jogar a granada
alias "-jumpaction" "-jump" // função para pular
bind "alt" "+jumpaction;+throwaction;-jumpaction" // executa todas essas funções

alias "+runthrow" "+forward;+jump;"
alias "-runthrow" "-jump;-forward"
bind v "+runthrow;+throwaction"

sv_cheats "true"
bind n "noclip"

fps_max 400 (instead of 0)
cl_updaterate 128
cl_interp 0.015625
r_csgo_water_effects false (locked behind by sv_cheats)
r_csgo_water_refraction false (locked behind sv_cheats)

- alias "+dropbomb" "slot5"
alias "-dropbomb" "drop"
bind "h" "+dropbomb;"

host_writeconfig
clear

echo "andre.cfg foi carregada com sucesso!"


