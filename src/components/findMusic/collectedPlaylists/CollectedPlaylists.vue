<template>
    <div class="collected-playlists-container">
        <h1 class="page-title">收藏的歌单</h1>
        
        <!-- 歌单列表 -->
        <div class="section">
            <h2 class="section-title">我收藏的歌单 ({{ collectedPlaylists.length }})</h2>
            <el-row :gutter="20">
                <el-col :span="4" v-for="(playlist, index) in collectedPlaylists" :key="index">
                    <div class="playlist-card" @click="goToPlaylist(playlist.id)">
                        <div class="playlist-cover-wrapper">
                            <el-image :src="playlist.coverImgUrl || 'imgs/logo.png'" class="playlist-cover" :preview-src-list="[playlist.coverImgUrl || 'imgs/logo.png']"></el-image>
                            <div class="play-overlay" @click.stop="playAll(playlist)">
                                <i class="el-icon-video-play"></i>
                            </div>
                        </div>
                        <p class="playlist-name">{{ playlist.name }}</p>
                        <p class="playlist-count">{{ playlist.trackCount }} 首歌曲</p>
                    </div>
                </el-col>
            </el-row>
            
            <el-empty v-if="collectedPlaylists.length === 0" description="暂无收藏的歌单"></el-empty>
        </div>
    </div>
</template>

<script>
export default {
    name: 'CollectedPlaylists',
    data() {
        return {
            collectedPlaylists: [],
            // 固定测试数据
            mockPlaylists: [
                {
                    id: 12345678,
                    name: '经典老歌回忆',
                    coverImgUrl: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 156,
                    subscribed: true,
                    trackIds: [{ id: 186016 }, { id: 185809 }]
                },
                {
                    id: 23456789,
                    name: '治愈系轻音乐精选',
                    coverImgUrl: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 89,
                    subscribed: true,
                    trackIds: [{ id: 186001 }, { id: 186025 }]
                },
                {
                    id: 34567890,
                    name: '运动健身必备歌单',
                    coverImgUrl: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 67,
                    subscribed: true,
                    trackIds: [{ id: 185833 }, { id: 41500639 }]
                },
                {
                    id: 45678901,
                    name: '深夜电台精选',
                    coverImgUrl: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 124,
                    subscribed: true,
                    trackIds: [{ id: 186029 }, { id: 186035 }]
                },
                {
                    id: 56789012,
                    name: '摇滚精神不朽',
                    coverImgUrl: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 78,
                    subscribed: true,
                    trackIds: [{ id: 186016 }]
                },
                {
                    id: 67890123,
                    name: '欧美热单TOP50',
                    coverImgUrl: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    trackCount: 200,
                    subscribed: true,
                    trackIds: [{ id: 185809 }]
                }
            ]
        }
    },
    created() {
        this.loadPlaylists()
        window.addEventListener('setItem', this.handleStorageChange)
    },
    beforeDestroy() {
        window.removeEventListener('setItem', this.handleStorageChange)
    },
    methods: {
        handleStorageChange() {
            const key = localStorage.getItem('lastKey')
            if (key === 'currentUserPlayList') {
                this.loadPlaylists()
            }
        },
        loadPlaylists() {
            const currentUserPlayList = JSON.parse(window.localStorage.getItem('currentUserPlayList') || '[]')
            const filteredPlaylists = currentUserPlayList.filter(item => item.subscribed)
            // 如果没有真实数据，使用测试数据
            this.collectedPlaylists = filteredPlaylists.length > 0 ? filteredPlaylists : this.mockPlaylists
        },
        goToPlaylist(id) {
            this.$router.push(`/songlist/${id}`)
        },
        playAll(playlist) {
            if (playlist.trackIds && playlist.trackIds.length > 0) {
                const songList = playlist.trackIds.map(item => item.id)
                this.$emit('playSongList', songList, songList[0])
            } else {
                this.$message.info('该歌单暂无歌曲')
            }
        }
    }
}
</script>

<style lang="less" scoped>
.collected-playlists-container {
    padding: 20px;
}

.page-title {
    font-size: 24px;
    font-weight: 600;
    margin-bottom: 30px;
    color: #333;
}

.section {
    margin-bottom: 40px;
}

.section-title {
    font-size: 18px;
    font-weight: 500;
    margin-bottom: 20px;
    padding-bottom: 10px;
    border-bottom: 2px solid #e0e0e0;
    color: #333;
}

.playlist-card {
    cursor: pointer;
    transition: transform 0.3s ease;
    
    &:hover {
        transform: translateY(-5px);
        
        .play-overlay {
            opacity: 1;
        }
    }
}

.playlist-cover-wrapper {
    position: relative;
    width: 100%;
    height: 140px;
}

.playlist-cover {
    width: 100%;
    height: 140px;
    border-radius: 8px;
    margin-bottom: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.play-overlay {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 50px;
    height: 50px;
    background-color: rgba(0, 0, 0, 0.6);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    opacity: 0;
    transition: opacity 0.3s ease;
    cursor: pointer;
    
    i {
        color: white;
        font-size: 24px;
        margin-left: 5px;
    }
}

.playlist-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 5px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.playlist-count {
    font-size: 12px;
    color: #999;
}
</style>