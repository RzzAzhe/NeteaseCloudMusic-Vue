<template>
    <div class="recent-container">
        <h1 class="page-title">最近播放</h1>
        
        <!-- 播放时间筛选 -->
        <div class="filter-section">
            <el-radio-group v-model="filterTime" size="small">
                <el-radio-button label="all">全部</el-radio-button>
                <el-radio-button label="today">今天</el-radio-button>
                <el-radio-button label="week">本周</el-radio-button>
                <el-radio-button label="month">本月</el-radio-button>
            </el-radio-group>
        </div>
        
        <!-- 最近播放的歌曲列表 -->
        <div class="section">
            <h2 class="section-title">最近播放的歌曲 ({{ filteredSongs.length }})</h2>
            <el-table :data="filteredSongs" stripe highlight-current-row style="width: 100%" @row-dblclick="playSong">
                <el-table-column label="#" width="50" align="center">
                    <template slot-scope="scope">
                        <span v-if="scope.$index < 9">0{{ scope.$index + 1 }}</span>
                        <span v-else>{{ scope.$index + 1 }}</span>
                    </template>
                </el-table-column>
                <el-table-column label="歌曲标题" min-width="200">
                    <template slot-scope="scope">
                        <div class="song-info">
                            <el-image :src="scope.row.cover" class="song-cover" :preview-src-list="[scope.row.cover]"></el-image>
                            <div class="song-detail">
                                <p class="song-name">{{ scope.row.name }}</p>
                                <p class="song-album">{{ scope.row.album }}</p>
                            </div>
                        </div>
                    </template>
                </el-table-column>
                <el-table-column label="歌手" prop="artist" min-width="150"></el-table-column>
                <el-table-column label="播放时间" prop="playTime" width="150" align="center"></el-table-column>
                <el-table-column label="播放次数" prop="playCount" width="100" align="center"></el-table-column>
                <el-table-column label="操作" width="100" align="center">
                    <template slot-scope="scope">
                        <el-tooltip content="播放" placement="top">
                            <el-button size="mini" icon="el-icon-video-play" class="action-btn play-btn" @click="playSong(scope.row)" circle></el-button>
                        </el-tooltip>
                    </template>
                </el-table-column>
            </el-table>
        </div>
        
        <!-- 最近播放的歌单 -->
        <div class="section">
            <h2 class="section-title">最近播放的歌单</h2>
            <el-row :gutter="20">
                <el-col :span="4" v-for="(playlist, index) in recentPlaylists" :key="index">
                    <div class="playlist-card" @click="goToPlaylist(playlist.id)">
                        <el-image :src="playlist.cover" class="playlist-cover" :preview-src-list="[playlist.cover]"></el-image>
                        <p class="playlist-name">{{ playlist.name }}</p>
                        <p class="playlist-playtime">上次播放: {{ playlist.lastPlayTime }}</p>
                    </div>
                </el-col>
            </el-row>
        </div>
        
        <!-- 最近播放的歌手 -->
        <div class="section">
            <h2 class="section-title">最近播放的歌手</h2>
            <el-row :gutter="20">
                <el-col :span="3" v-for="(artist, index) in recentArtists" :key="index">
                    <div class="artist-card" @click="goToArtist(artist.id)">
                        <el-image :src="artist.cover" class="artist-cover" :preview-src-list="[artist.cover]" fit="cover"></el-image>
                        <p class="artist-name">{{ artist.name }}</p>
                        <p class="artist-playtime">{{ artist.playCount }}次播放</p>
                    </div>
                </el-col>
            </el-row>
        </div>
    </div>
</template>

<script>
export default {
    name: 'Recent',
    data() {
        return {
            // 筛选时间
            filterTime: 'all',
            // 最近播放的歌曲固定数据
            recentSongs: [
                {
                    id: 1,
                    name: '晴天',
                    artist: '周杰伦',
                    album: '叶惠美',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-22 14:30',
                    playCount: 15
                },
                {
                    id: 2,
                    name: '夜曲',
                    artist: '周杰伦',
                    album: '十一月的萧邦',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-22 13:45',
                    playCount: 12
                },
                {
                    id: 3,
                    name: '青花瓷',
                    artist: '周杰伦',
                    album: '我很忙',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-21 20:15',
                    playCount: 8
                },
                {
                    id: 4,
                    name: '七里香',
                    artist: '周杰伦',
                    album: '七里香',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-21 18:30',
                    playCount: 6
                },
                {
                    id: 5,
                    name: '稻香',
                    artist: '周杰伦',
                    album: '魔杰座',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-20 22:00',
                    playCount: 10
                },
                {
                    id: 6,
                    name: '告白气球',
                    artist: '周杰伦',
                    album: '周杰伦的床边故事',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-18 15:20',
                    playCount: 7
                },
                {
                    id: 7,
                    name: '烟花易冷',
                    artist: '周杰伦',
                    album: '跨时代',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-15 11:30',
                    playCount: 5
                },
                {
                    id: 8,
                    name: '红尘客栈',
                    artist: '周杰伦',
                    album: '12新作',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playTime: '2026-04-10 09:45',
                    playCount: 4
                }
            ],
            // 最近播放的歌单固定数据
            recentPlaylists: [
                {
                    id: 2001,
                    name: '华语流行精选',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-22'
                },
                {
                    id: 2002,
                    name: '欧美热单TOP50',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-20'
                },
                {
                    id: 2003,
                    name: '治愈系轻音乐',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-18'
                },
                {
                    id: 2004,
                    name: '经典老歌回忆',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-15'
                },
                {
                    id: 2005,
                    name: '运动健身必备',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-12'
                },
                {
                    id: 2006,
                    name: '深夜电台精选',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    lastPlayTime: '2026-04-10'
                }
            ],
            // 最近播放的歌手固定数据
            recentArtists: [
                {
                    id: 3001,
                    name: '周杰伦',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 89
                },
                {
                    id: 3002,
                    name: '林俊杰',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 45
                },
                {
                    id: 3003,
                    name: '陈奕迅',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 38
                },
                {
                    id: 3004,
                    name: '薛之谦',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 32
                },
                {
                    id: 3005,
                    name: '邓紫棋',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 28
                },
                {
                    id: 3006,
                    name: 'Taylor Swift',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 25
                },
                {
                    id: 3007,
                    name: 'Adele',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 22
                },
                {
                    id: 3008,
                    name: 'Ed Sheeran',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: 18
                }
            ]
        }
    },
    computed: {
        // 所有歌曲的ID列表
        songListInfo() {
            return this.recentSongs.map(song => song.id);
        },
        // 根据筛选条件过滤歌曲
        filteredSongs() {
            const today = '2026-04-22';
            const weekStart = '2026-04-16';
            const monthStart = '2026-04-01';
            
            return this.recentSongs.filter(song => {
                const playDate = song.playTime.split(' ')[0];
                switch(this.filterTime) {
                    case 'today':
                        return playDate === today;
                    case 'week':
                        return playDate >= weekStart && playDate <= today;
                    case 'month':
                        return playDate >= monthStart && playDate <= today;
                    default:
                        return true;
                }
            });
        }
    },
    methods: {
        // 播放歌曲
        playSong(row) {
            this.$emit('setSongListInfo', this.songListInfo, row.id, row);
        },
        // 跳转到歌单页面
        goToPlaylist(id) {
            this.$router.push(`/songlist/${id}`);
        },
        // 跳转到歌手页面
        goToArtist(id) {
            this.$router.push(`/singer/${id}`);
        }
    }
}
</script>

<style lang="less" scoped>
.recent-container {
    padding: 20px;
}

.page-title {
    font-size: 24px;
    font-weight: 600;
    margin-bottom: 30px;
    color: #333;
}

.filter-section {
    margin-bottom: 20px;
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

.song-info {
    display: flex;
    align-items: center;
}

.song-cover {
    width: 50px;
    height: 50px;
    border-radius: 6px;
    margin-right: 15px;
}

.song-detail {
    display: flex;
    flex-direction: column;
}

.song-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 3px;
}

.song-album {
    font-size: 12px;
    color: #999;
}

.playlist-card {
    cursor: pointer;
    transition: transform 0.3s ease;
    
    &:hover {
        transform: translateY(-5px);
    }
}

.playlist-cover {
    width: 100%;
    height: 140px;
    border-radius: 8px;
    margin-bottom: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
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

.playlist-playtime {
    font-size: 12px;
    color: #999;
}

.artist-card {
    cursor: pointer;
    transition: transform 0.3s ease;
    text-align: center;
    
    &:hover {
        transform: translateY(-5px);
    }
}

.artist-cover {
    width: 100%;
    height: 100px;
    border-radius: 50%;
    margin-bottom: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.artist-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 3px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.artist-playtime {
    font-size: 12px;
    color: #999;
}

// 操作按钮样式
.action-btn {
    margin: 0 5px;
    transition: all 0.3s ease;
    border: none;
}

.play-btn {
    background-color: #ecf5ff;
    color: #409eff;
    
    &:hover {
        background-color: #409eff;
        color: white;
        transform: scale(1.1);
    }
}

::v-deep .el-table {
    th {
        background-color: #f5f7fa;
        color: #909399;
        font-weight: 500;
    }
    
    td {
        padding: 12px 0;
    }
    
    .el-table__row:hover > td {
        background-color: #f5f7fa;
    }
}
</style>