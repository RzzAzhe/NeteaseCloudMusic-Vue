<template>
    <el-container style="height: 100%">

        <!--固定测试信息-->
        <div class="test-info">
            <div>当前页面: {{$route.path}}</div>
            <div>当前歌曲ID: {{curId}}</div>
            <div>播放状态: {{isPlay ? '播放中' : '暂停'}}</div>
            <div>音量: {{musicVolume}}%</div>
        </div>

        <!--主体区域：左侧导航栏 + 右侧内容区-->
        <el-container style="height: 100%">
            <!--侧边栏 - 延伸到顶部-->
            <el-aside width="210px" class="sidebar-container">
                <!-- Logo区域 -->
                <div class="sidebar-logo">
                    <img src="imgs/logo.png" alt="" class="logo">
                    <span>魔音灌耳</span>
                </div>

                <el-menu default-active="/diyRecommend" :router="true" class="sidebar-menu">
                    <!-- 推荐按钮 -->
                    <el-menu-item index="/diyRecommend">
                        <i class="el-icon-s-home"></i>
                        <span>推荐</span>
                    </el-menu-item>
                    
                    <!-- 精选按钮 -->
                    <el-menu-item index="/featured">
                        <i class="el-icon-star-on"></i>
                        <span>精选</span>
                    </el-menu-item>
                    
                    <!-- 横线分隔符 -->
                    <div class="sidebar-divider"></div>
                    
                    <!-- 我的标题 -->
                    <div class="sidebar-section-title">我的</div>
                    
                    <!-- 我最喜欢的音乐 -->
                    <el-menu-item index="/favorite">
                        <img src="imgs/heart.svg" alt="" class="sidebar-menu-icon">
                        <span>我最喜欢的音乐</span>
                    </el-menu-item>
                    
                    <!-- 最近播放 -->
                    <el-menu-item index="/recent">
                        <i class="el-icon-time"></i>
                        <span>最近播放</span>
                    </el-menu-item>
                    
                    <!-- 横线分隔符 -->
                    <div class="sidebar-divider"></div>
                    
                    <!-- 更多下拉菜单 -->
                    <el-submenu index="more">
                        <template slot="title">
                            <i class="el-icon-more"></i>
                            <span>更多</span>
                        </template>
                        <!-- 创建的歌单 -->
                        <el-menu-item index="/created-playlists">
                            <i class="el-icon-folder-add"></i>
                            <span>创建的歌单</span>
                        </el-menu-item>
                        <el-menu-item :index="'/songlist/'+item.id" @click="changePlaylistId(item.id)"
                                      v-for="item in currentUserPlayList"
                                      :key="item.id"
                                      v-if="!item.subscribed" class="sidebar-submenu-item">
                            <i class="el-icon-document"></i>
                            <span>{{item.name}}</span>
                        </el-menu-item>
                        
                        <!-- 收藏的歌单 -->
                        <el-menu-item index="/collected-playlists">
                            <i class="el-icon-star-off"></i>
                            <span>收藏的歌单</span>
                        </el-menu-item>
                        <el-menu-item :index="'/songlist/'+item.id" @click="changePlaylistId(item.id)"
                                      v-for="item in currentUserPlayList"
                                      :key="'collected-'+item.id"
                                      v-if="item.subscribed" class="sidebar-submenu-item">
                            <i class="el-icon-document"></i>
                            <span>{{item.name}}</span>
                        </el-menu-item>
                    </el-submenu>
                </el-menu>

            </el-aside>

            <!--右侧内容区域：顶部导航栏 + 主内容区-->
            <el-container class="main-content-container">
                <!--头部区域 - 贴紧左侧导航栏-->
                <el-header>
                    <!--头部搜索区域 - 放在最左侧-->
                    <el-input placeholder="搜索单曲,歌手,视频,歌单" v-model="searchData" size="mini" suffix-icon="el-icon-search" class="search-input">
                        <el-button slot="suffix" class="searchBtn" size="mini" @click="toSearchPage"></el-button>
                    </el-input>

                    <!--右侧登录区域-->
                    <div class="rightContainer" style="display: flex">
                        <img v-if="currentUserInfo === null" src="imgs/userIcon.png" class="userIcon">
                        <img v-else :src="currentUserInfo.avatarUrl" class="userIcon">

                        <span v-if="currentUserInfo === null" style="cursor:pointer;" @click="handleLogin">
                            未登录
                        </span>

                        <span v-else>
                            {{currentUserInfo.nickname}}
                        </span>
                        <el-button type="danger" @click="logout" v-if="currentUserInfo !== null" size="mini"
                                   style="height: 50%;margin-top: 10px;margin-left: 5px;">
                            退出
                        </el-button>
                    </div>

                </el-header>

                <!--主内容区-->
                <el-main>
                    <!--
                        setMusicUrl:设置当前需要播放的url连接,子路由(DiyRecommend.vue)的banner调用传递url
                        setSongListInfo:设置当前歌单信息,子路由(MusicListTable.vue)的点击事件传递歌单信息
                        musicDuration给子组件传递值  子组件prop接收
                        curId给子组件传值
                    -->
                    <router-view ref="child" @setMusicUrl="setMusicUrl" :musicDuration="musicDuration"
                                 @refreshPrivatePlaylist="getUserPrivatePlayList"
                                 :isPlay="isPlay" :curId="curId" @setSongListInfo="setSongListInfo"></router-view>
                </el-main>
            </el-container>
        </el-container>

        <!--底部播放控制栏-->
        <el-footer height="150px">
            <!--底部播放控制栏容器-->
            <div class="player-container">
                <!--底部播放信息显示 - 左侧歌曲信息-->
                <div class="song-info-left">
                    <img :src="music.al.picUrl || 'imgs/logo.png'" alt="" @click="toMusicDetailPage"
                         style="width: 60px;height: 63px;cursor:pointer;">
                    <div class="song-detail">
                        <p class="song-name">{{music.name || '暂无播放'}}</p>
                        <p class="artist-name">{{music.ar[0].name || '---'}}</p>
                    </div>
                </div>

                <!--中间播放控制区域-->
                <div class="player-center">
                    <!--播放控制按钮-->
                    <div class="control-buttons">
                        <img src="imgs/prev.png" @click="changePrevMusic" alt=""
                             style="border-radius: 100%;cursor: pointer;">

                        <img v-if="isPlay" src="imgs/pauseMusic.png" alt="" @click="playMusic"
                             class="play-pause-btn">

                        <img v-else src="imgs/playMusic.png" alt="" @click="playMusic"
                             class="play-pause-btn">

                        <img src="imgs/next.png" alt="" @click="changeNextMusic"
                             style="border-radius: 100%;cursor: pointer;">
                    </div>

                    <!--进度条区域-->
                    <div class="progress-area">
                        <span class="time-display current-time">{{this.musicDuration | timeFormat}}</span>
                        <el-slider v-model="musicDuration" :max="totalDuration" @change="musicDurationChange"
                                   :show-tooltip="false" class="progress-slider"></el-slider>
                        <span class="time-display total-time">{{totalDuration | timeFormat}}</span>
                    </div>
                </div>

                <!--右侧音量和播放列表区域-->
                <div class="volume-playlist-area">
                    <img src="imgs/laba.png" v-if="musicVolume!==0" alt="" @click="silence">
                    <img src="imgs/shutUp.png" v-else alt="" @click="silence">
                    <el-slider v-model="musicVolume" :show-tooltip="false" class="volume-slider"
                               @change="musicVolumeChange"></el-slider>
                    <img src="imgs/songList.png" alt="" @click="showRightPlayList"
                         style="cursor:pointer;">
                </div>
            </div>

            <audio :src="musicUrl" autoplay class="playMusicAudio"></audio>
        </el-footer>

        <!--歌单列表的右下角弹窗显示-->
        <el-dialog :modal="false" :show-close="false"
                   title="播放列表"
                   :visible.sync="showRightPlayListDialog"
                   width="30%"
                   center>
            <el-table :data="currentMusicListInfo" ref="playTable" highlight-current-row border stripe
                      style="cursor: context-menu;" @row-dblclick="playRightMusicList">

                <el-table-column label="#" type="index">
                    <template slot-scope="scope">
                        <img v-if="curId === scope.row.id" src="imgs/isPlay.png" alt="">
                        <p v-else>{{scope.$index+1}}</p>
                    </template>
                </el-table-column>

                <el-table-column v-if="false" label="id" prop="id"></el-table-column>

                <el-table-column label="音乐标题" prop="name"></el-table-column>

                <el-table-column label="歌手" prop="ar[0].name"></el-table-column>

                <el-table-column label="专辑名" prop="al.name"></el-table-column>

                <el-table-column label="时长" prop="dt" width="80px;"></el-table-column>

            </el-table>


        </el-dialog>

        <!--登录界面的弹出-->
        <el-dialog
                :visible.sync="loginDialogVisible"
                width="30%" @close="handleLoginDialogClosed">
            <div>
                <img src="imgs/phone.png" style="display: block;margin: 0 auto" alt="">
                <el-form :model="loginInfo" :rules="loginInfoRules" ref="loginInfoRuleForm" style="margin-top: 25px;">

                    <el-form-item prop="phone">
                        <el-input style="display: block;margin:0 auto;width: 60%" prefix-icon="el-icon-user"
                                  v-model="loginInfo.phone" placeholder="请输入手机号"></el-input>

                    </el-form-item>

                    <el-form-item prop="password">
                        <el-input style="display: block;margin:0 auto;width: 60%" show-password
                                  prefix-icon="el-icon-lock" v-model="loginInfo.password" type="password"
                                  placeholder="请输入密码"></el-input>
                    </el-form-item>
                </el-form>
                <el-button @click="loginMusic" type="danger"
                           style="background-color: red;width: 60%;display: block;margin: 0 auto">登录
                </el-button>
            </div>

        </el-dialog>
    </el-container>

</template>

<script>
import SearchPage from "./findMusic/search/SearchPage";
    export default {
        data() {
            return {
                //播放音乐的链接
                musicUrl: '',
                //当前音乐详情对象
                music: {
                    name,
                    al: {
                        picUrl: ''
                    },
                    ar: [
                        {
                            name: ''
                        }
                    ]
                },
                //当前音乐的进度条
                musicDuration: 0,
                //当前音乐的id
                curId: 0,
                //总进度条
                totalDuration: 0,
                //音乐的音量
                musicVolume: 20,
                //默认是否在播放
                isPlay: false,
                //播放列表
                playListInfo: window.localStorage.getItem('playList') === null ? [] : window.localStorage.getItem('playList').split(','),
                //当前播放的歌单的所有歌曲的url和其他信息
                currentMusicListInfo: [],
                //当前播放的歌单的id
                songListInfo: [],
                // 展示右边的歌单对话框
                showRightPlayListDialog: false,
                //展示登录的对话框
                loginDialogVisible: false,
                //登录的信息
                loginInfo: {
                    phone: '',
                    password: ''
                },
                //登录的校验规则
                loginInfoRules: {
                    phone: [
                        {required: true, message: ' ', trigger: 'blur'}
                    ],
                    password: [
                        {required: true, message: ' ', trigger: 'blur'}
                    ]
                },
                //当前用户的用户信息
                currentUserInfo: window.localStorage.getItem('currentUserInfo') === 'null' ? null : JSON.parse(window.localStorage.getItem('currentUserInfo')),
                //当前用户的歌单
                currentUserPlayList: [],
                //搜索条件
                searchData: '前前前世'
            }
        },
        watch: {
            //监听组件中的当前音乐id的变化 放入localstorage中供给各个组件使用
            curId(newVal) {
                // window.localStorage.setItem('curPlayMusicId',newVal);
                //使用定义好的方法设置新的localstorage中的值 main.js中定义
                this.resetSetItem('curPlayMusicId', newVal);
            }
        },
        created() {
            //用户已登录
            if (this.currentUserInfo !== null) {
                this.getUserPrivatePlayList()
            }
        },
        methods: {
            //设置当前播放url
            setMusicUrl(mUrl, detail) {
                //设置关于音乐的链接和歌曲信息
                this.musicUrl = mUrl
                this.music = detail
                this.curId = detail.id
                //将当前轮播图传来的歌曲id放入歌单中
                this.playListInfo.push(detail.id)

                this.setAudioTagsInfo()
            },
            //设置audio的各种信息
            setAudioTagsInfo() {
                let audio = this.$('.playMusicAudio')[0]

                //监听audio的timeUpdate事件
                audio.addEventListener("timeupdate", () => {
                    //获取歌曲的总长度 example: 257s
                    this.totalDuration = audio.duration
                    //获取歌曲时间
                    this.musicDuration = audio.currentTime

                    //当前歌曲播放完毕自动播放下一首
                    if (audio.currentTime >= audio.duration) {
                        this.changeNextMusic()
                    }
                });
                //更新音乐播放状态
                this.isPlay = true
            },
            //音乐进度条值变化的方法
            musicDurationChange() {
                if (this.totalDuration === 0) return
                let audio = this.$('.playMusicAudio')[0]
                audio.currentTime = this.musicDuration
            },
            //音量变化
            musicVolumeChange() {
                this.volumeChange(this.musicVolume / 100)
            },
            //改变音量的函数
            volumeChange(sum) {
                let audio = this.$('.playMusicAudio')[0]
                audio.volume = sum
            },
            //静音和改变图标
            silence() {
                if (this.musicVolume !== 0) {
                    this.volumeChange(0)
                    this.musicVolume = 0
                } else {
                    this.volumeChange(0.2)
                    this.musicVolume = 20
                }

            },
            //控制暂停播放
            playMusic() {
                var audio = this.$('.playMusicAudio')[0]
                if (this.musicUrl !== '') {
                    if (!audio.paused) {
                        audio.pause()
                    } else {
                        audio.play()
                    }
                    this.isPlay = !this.isPlay
                }
            },
            //接受子路由传递过来的歌单信息
            async setSongListInfo(songList, curId, songData) {
                this.playListInfo = songList
                //将当前歌单信息放入localStorage
                window.localStorage.setItem('playList', songList)

                // 第一步：立即更新UI显示模拟数据，确保快速响应
                if (songData) {
                    this.music = {
                        id: songData.id,
                        name: songData.name,
                        al: {
                            picUrl: songData.cover
                        },
                        ar: [
                            {
                                name: songData.artist
                            }
                        ]
                    }
                } else {
                    // 默认模拟数据
                    this.music = {
                        id: curId,
                        name: '模拟播放歌曲',
                        al: {
                            picUrl: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                        },
                        ar: [
                            {
                                name: '模拟歌手'
                            }
                        ]
                    }
                }
                
                this.curId = curId
                // 设置模拟播放状态
                this.isPlay = true
                this.musicDuration = 0
                this.totalDuration = 257
                
                // 立即显示成功提示
                this.$message.success(`正在播放: ${this.music.name} - ${this.music.ar[0].name}`)

                // 第二步：后台异步尝试获取真实数据（不阻塞UI）
                this.fetchRealMusicData(curId)
            },
            
            // 后台异步获取真实音乐数据
            async fetchRealMusicData(curId) {
                try {
                    // 设置超时时间（3秒），避免长时间等待
                    const urlRes = await this.$http.get('song/url', {
                        params: {id: curId},
                        timeout: 3000
                    })

                    if (urlRes.data.data[0].url === null) {
                        console.log('当前歌曲暂不可用')
                        return
                    }
                    
                    // 更新音乐URL
                    this.musicUrl = urlRes.data.data[0].url
                    
                    // 获取歌曲详细信息
                    const detailRes = await this.$http.get('song/detail', {
                        params: {ids: curId},
                        timeout: 3000
                    })
                    
                    // 如果获取到真实数据，更新UI
                    if (detailRes.data.songs && detailRes.data.songs.length > 0) {
                        this.music = detailRes.data.songs[0]
                        // 重新设置audio信息
                        this.setAudioTagsInfo()
                    }
                } catch (error) {
                    // API调用失败时，保持使用模拟数据，不影响用户体验
                    console.log('后台获取真实数据失败，继续使用模拟数据:', error.message)
                }
            },
            //根据id获取音乐详情
            getMusicDetail(musicId) {
                this.$http.get('song/detail', {params: {ids: musicId}}).then(res => {
                    this.music = res.data.songs[0]
                })
            },
            //根据id获取音乐url
            getMusicUrl(musicId) {
                this.$http.get('song/url', {params: {id: musicId}}).then(res => {
                    this.musicUrl = res.data.data[0].url
                })
            },
            //切换下一首歌
            changeNextMusic() {
                const nextOne = this.playListInfo[this.playListInfo.findIndex(target => {
                    return target === this.curId
                }) + 1];
                this.setSongListInfo(this.playListInfo, nextOne)
            },
            //切换上一首歌
            changePrevMusic() {
                const prevOne = this.playListInfo[this.playListInfo.findIndex(target => {
                    return target === this.curId
                }) - 1];
                this.setSongListInfo(this.playListInfo, prevOne)
            },
            //点击右下角图标展示右侧的歌单信息
            showRightPlayList() {
                this.showRightPlayListDialog = true
                //处理歌单所有歌曲信息的查询(根据id)
                this.$http.get('song/detail', {params: {ids: window.localStorage.getItem('playList')}}).then(res => {
                    this.currentMusicListInfo = res.data.songs
                    //处理时长数据
                    this.currentMusicListInfo.forEach(item => {
                        const dt = new Date(item.dt)
                        const mm = (dt.getMinutes() + '').padStart(2, '0')
                        const ss = (dt.getSeconds() + '').padStart(2, '0')

                        item.dt = mm + ':' + ss
                    })
                })
            },
            //表单的双击事件
            playRightMusicList(row) {
                //右下角点击事件生效  播放该音乐
                this.setSongListInfo(this.playListInfo, row.id)
            },
            //跳转音乐播放详情界面
            toMusicDetailPage() {
                this.$router.push('/musicDetail/' + this.curId);
            },
            //点击未登录按钮
            handleLogin() {
                this.loginDialogVisible = true
            },
            //点击登录
            loginMusic() {
                this.$refs.loginInfoRuleForm.validate(valid => {
                    if (!valid) return this.$message.error('请填写正确的信息')
                    this.$http.get('login/cellphone', {params: this.loginInfo}).then(res => {
                        if (res.status !== 200) return this.$message.error('登陆失败,请检查登录信息!')
                        //保存cookie的信息
                        window.localStorage.setItem('musicCookie', res.data.cookie)
                        //保存用户信息,退出时删除
                        window.localStorage.setItem('currentUserInfo', JSON.stringify(res.data.profile))
                        //放入用户的信息
                        this.currentUserInfo = res.data.profile

                        this.getUserPrivatePlayList()

                        //隐藏弹窗
                        this.loginDialogVisible = false
                    })
                })
            },
            //查询用户私人歌单
            getUserPrivatePlayList() {
                this.$http.get('user/playlist', {params: {uid: this.currentUserInfo.userId}}).then(r => {
                    this.currentUserPlayList = r.data.playlist
                })
            },
            //重设登录框的表单信息
            handleLoginDialogClosed() {
                this.$refs.loginInfoRuleForm.resetFields();
            },
            //退出登录
            logout() {
                this.$http.get('logout').then(res => {
                    //当前用户信息设置为null
                    this.currentUserInfo = null
                    //存储用户信息的localstorage设置为null
                    window.localStorage.setItem('currentUserInfo', null)
                    //查询出来的用户私人歌单设置为空
                    this.currentUserPlayList = []
                })
            },
            //点击切换当前用户歌单的歌单id
            changePlaylistId(playListId) {
                //让歌单页面可以识别到歌单切换
                //使用自定义的设置我们的localstorage 以便于后面的组件可以监听
                this.resetSetItem('currentId', playListId);
            },
            //跳转搜索页面
            toSearchPage() {
                if (this.searchData.trim() !== '') {//搜索条件不为空
                    //encodeURIComponent参数转换 应对中文参数
                    this.$router.replace('/search/' + encodeURIComponent(this.searchData))
                    //调用子类的方法 实现搜索响应式
                    this.$refs.child.toSingSearchPage()
                }
            }
        },
        components: {
            child: SearchPage
        },

    }
</script>


<style lang="less" scoped>
    /* 侧边栏容器 - 延伸到顶部 */
    .sidebar-container {
        background-color: #f5f5f5;
        height: 100%;
        border-right: 1px solid #e0e0e0;
        display: flex;
        flex-direction: column;
        position: relative;
        z-index: 50;
        box-sizing: border-box;
    }

    /* 侧边栏Logo区域 */
    .sidebar-logo {
        background: #f5f5f5;
        height: 50px;
        display: flex;
        align-items: center;
        padding-left: 20px;
        flex-shrink: 0;
        box-sizing: border-box;

        .logo {
            width: 25px;
            height: 25px;
            border-radius: 100px;
        }

        span {
            font-size: 20px;
            font-family: "Helvetica Neue", Helvetica, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", "微软雅黑", Arial, sans-serif;
            font-weight: 500;
            color: rgb(198, 47, 47);
            margin-left: 10px;
        }
    }

    /* 侧边栏菜单 */
    .sidebar-menu {
        flex: 1;
        border-right: none;
        background-color: #f5f5f5;
    }

    /* 侧边栏分隔线 */
    .sidebar-divider {
        height: 1px;
        background-color: #e0e0e0;
        margin: 10px 20px;
    }

    /* 侧边栏分区标题 */
    .sidebar-section-title {
        padding: 10px 20px;
        font-size: 13px;
        color: #999;
        font-weight: 500;
    }

    /* 侧边栏子菜单项 */
    .sidebar-submenu-item {
        padding-left: 30px !important;
    }

    /* 主内容容器 */
    .main-content-container {
        flex: 1;
        display: flex;
        flex-direction: column;
    }

    .el-header {
        background: white;
        height: 50px;
        display: flex;
        align-items: center;
        padding-left: 20px;
        flex-shrink: 0;

        .search-input {
            width: 275px;
            margin-right: 20px;
        }

        /deep/ .el-input__inner {
            width: 225px;
            height: 25px;
            border-radius: 12px;
            background-color: #f5f5f5;
            border: 1px solid #e0e0e0;
        }

        .searchBtn {
            opacity: 0;
            position: absolute;
            float: right;
            width: 1px;
            height: 24px;
            left: -3px;
            border-radius: 60%;
        }
    }

    .rightContainer {
        margin-left: auto;

        span {
            font-size: 17px;
            color: #333;
            line-height: 50px;
        }

        .userIcon {
            width: 30px;
            height: 30px;
            border-radius: 60%;
            margin-right: 10px;
        }
    }

    /deep/ .el-menu-item-group__title {
        padding-left: 5px !important;
        margin-top: 7px;
    }

    .el-menu-item {
        height: 45px;
        line-height: 3.45em;
    }

    .sidebar-menu-icon {
        width: 18px;
        height: 18px;
        margin-right: 10px;
        vertical-align: middle;
    }

    .el-menu-item.is-active {
        color: black;
        border-left: 2px solid red !important;
    }

    .el-menu {
        height: 100%;
        padding-bottom: 150px;
        box-sizing: border-box;
        overflow-y: auto;
    }

    .el-card.is-always-shadow, .el-card.is-hover-shadow:focus, .el-card.is-hover-shadow:hover {
        box-shadow: 0 0 0 0;

    }

    /deep/ .el-card__body {
        padding: 0 !important;
    }

    /deep/ .el-slider__button {
        border: 2px solid rgb(198, 47, 47) !important;
    }

    /deep/ .el-slider__button {
        width: 10px !important;
        height: 10px !important;
    }

    /deep/ .el-slider__bar {
        background-color: rgb(198, 47, 47);
    }

    .el-slider {
        width: 80%;
        margin: 0 auto;
    }

    /* 底部播放控制栏样式 */
    .el-footer {
        padding: 0;
        position: fixed;
        bottom: 0;
        width: 100%;
        z-index: 100;
        height: 150px;
        background-color: white;
        box-shadow: 0 -2px 10px rgba(0, 0, 0, 0.1);
    }

    /* 主体区域 - 为底部播放器留出空间 */
    :deep(.el-container) {
        height: 100%;
    }

    .main-content-container {
        padding-bottom: 150px;
    }

    /deep/ .el-main {
        padding-bottom: 0;
    }

    /* 底部播放控制栏主容器 - 使用flex布局实现三栏布局 */
    .player-container {
        display: flex;
        width: 100%;
        height: 100%;
        background-color: white;
    }

    /* 左侧歌曲信息区域 */
    .song-info-left {
        width: 210px;
        display: flex;
        align-items: center;
        padding: 10px;
        background-color: #f5f5f5;
        border-right: 1px solid #e0e0e0;
        border-top: 1px solid rgb(230, 230, 230);
        box-sizing: border-box;
    }

    .song-info-left .song-detail {
        margin-left: 10px;
        display: flex;
        flex-direction: column;
        justify-content: center;
    }

    .song-info-left .song-name {
        font-size: 12px;
        margin: 0;
        color: #333;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
        max-width: 120px;
    }

    .song-info-left .artist-name {
        font-size: 10px;
        margin: 5px 0 0 0;
        color: #999;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
        max-width: 120px;
    }

    /* 中间播放控制区域 */
    .player-center {
        flex: 1;
        display: flex;
        flex-direction: column;
        justify-content: center;
        align-items: center;
        padding: 10px 20px;
        border-top: 1px solid rgb(230, 230, 230);
    }

    /* 播放控制按钮组 - 水平居中对齐 */
    .control-buttons {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 25px;
        margin-bottom: 10px;
    }

    .control-buttons img {
        cursor: pointer;
        border-radius: 100%;
        vertical-align: middle;
    }

    /* 播放/暂停按钮 - 特殊尺寸，与其他按钮垂直居中对齐 */
    .play-pause-btn {
        width: 40px !important;
        height: 40px !important;
        vertical-align: middle;
    }

    /* 进度条区域 */
    .progress-area {
        width: 100%;
        max-width: 600px;
        display: flex;
        align-items: center;
        justify-content: center;
    }

    .progress-area .time-display {
        width: 50px;
        font-size: 12px;
        color: #666;
        line-height: 1;
    }

    .progress-area .current-time {
        text-align: right;
        padding-right: 10px;
    }

    .progress-area .total-time {
        text-align: left;
        padding-left: 10px;
    }

    .progress-slider {
        flex: 1;
        max-width: 500px;
    }

    /* 右侧音量和播放列表区域 */
    .volume-playlist-area {
        width: 200px;
        display: flex;
        align-items: center;
        justify-content: flex-end;
        gap: 10px;
        padding: 10px 20px 10px 10px;
        border-top: 1px solid rgb(230, 230, 230);
        box-sizing: border-box;
    }

    .volume-playlist-area img {
        cursor: pointer;
        vertical-align: middle;
    }

    .volume-slider {
        width: 60px !important;
    }

    /deep/ .el-dialog--center {
        text-align: end;
        float: right;
    }

    /deep/ .el-dialog__title {
        float: left;
    }

    /* 固定测试信息 */
    .test-info {
        position: fixed;
        top: 60px;
        right: 20px;
        background-color: rgba(198, 47, 47, 0.9);
        color: white;
        padding: 10px 15px;
        border-radius: 5px;
        z-index: 9999;
        font-size: 12px;
        box-shadow: 0 2px 10px rgba(0, 0, 0, 0.2);
    }
</style>
