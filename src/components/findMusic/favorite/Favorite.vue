<template>
    <div class="favorite-container">
        <h1 class="page-title">我最喜欢的音乐</h1>
        
        <!-- 收藏的歌曲列表 -->
        <div class="section">
            <h2 class="section-title">收藏的歌曲 ({{ favoriteSongs.length }})</h2>
            <el-table :data="favoriteSongs" stripe highlight-current-row style="width: 100%" @row-dblclick="playSong">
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
                <el-table-column label="时长" prop="duration" width="100" align="center"></el-table-column>
                <el-table-column label="操作" width="150" align="center">
                    <template slot-scope="scope">
                        <el-tooltip content="播放" placement="top">
                            <el-button size="mini" icon="el-icon-video-play" class="action-btn play-btn" @click="playSong(scope.row)" circle></el-button>
                        </el-tooltip>
                        <el-tooltip content="取消收藏" placement="top">
                            <el-button size="mini" icon="el-icon-delete" class="action-btn remove-btn" @click="removeFavorite(scope.$index)" circle></el-button>
                        </el-tooltip>
                    </template>
                </el-table-column>
            </el-table>
        </div>
        
        <!-- 收藏的歌单 -->
        <div class="section">
            <h2 class="section-title">收藏的歌单</h2>
            <el-row :gutter="20">
                <el-col :span="4" v-for="(playlist, index) in favoritePlaylists" :key="index">
                    <div class="playlist-card" @click="goToPlaylist(playlist.id)">
                        <el-image :src="playlist.cover" class="playlist-cover" :preview-src-list="[playlist.cover]"></el-image>
                        <p class="playlist-name">{{ playlist.name }}</p>
                        <p class="playlist-count">{{ playlist.songCount }} 首歌曲</p>
                    </div>
                </el-col>
            </el-row>
        </div>
    </div>
</template>

<script>
export default {
    name: 'Favorite',
    data() {
        return {
            // 收藏的歌曲固定数据（使用真实的网易云音乐歌曲ID）
            favoriteSongs: [
                {
                    id: 186016,
                    name: '晴天',
                    artist: '周杰伦',
                    album: '叶惠美',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '04:29'
                },
                {
                    id: 185809,
                    name: '夜曲',
                    artist: '周杰伦',
                    album: '十一月的萧邦',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '03:46'
                },
                {
                    id: 186001,
                    name: '青花瓷',
                    artist: '周杰伦',
                    album: '我很忙',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '03:59'
                },
                {
                    id: 186025,
                    name: '七里香',
                    artist: '周杰伦',
                    album: '七里香',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '04:59'
                },
                {
                    id: 185833,
                    name: '稻香',
                    artist: '周杰伦',
                    album: '魔杰座',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '03:43'
                },
                {
                    id: 41500639,
                    name: '告白气球',
                    artist: '周杰伦',
                    album: '周杰伦的床边故事',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '03:26'
                },
                {
                    id: 186029,
                    name: '烟花易冷',
                    artist: '周杰伦',
                    album: '跨时代',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '04:23'
                },
                {
                    id: 186035,
                    name: '红尘客栈',
                    artist: '周杰伦',
                    album: '12新作',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    duration: '04:33'
                }
            ],
            // 收藏的歌单固定数据
            favoritePlaylists: [
                {
                    id: 1001,
                    name: '华语经典老歌',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 156
                },
                {
                    id: 1002,
                    name: '治愈系轻音乐',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 89
                },
                {
                    id: 1003,
                    name: '运动健身必备',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 67
                },
                {
                    id: 1004,
                    name: '深夜电台精选',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 124
                },
                {
                    id: 1005,
                    name: '摇滚精神不朽',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 78
                },
                {
                    id: 1006,
                    name: '欧美热单TOP50',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    songCount: 200
                }
            ]
        }
    },
    computed: {
        // 所有收藏歌曲的ID列表
        songListInfo() {
            return this.favoriteSongs.map(song => song.id);
        }
    },
    methods: {
        // 播放歌曲
        playSong(row) {
            this.$emit('setSongListInfo', this.songListInfo, row.id, row);
        },
        // 取消收藏
        removeFavorite(index) {
            this.$confirm('确定要取消收藏这首歌曲吗？', '提示', {
                confirmButtonText: '确定',
                cancelButtonText: '取消',
                type: 'warning'
            }).then(() => {
                this.favoriteSongs.splice(index, 1);
                this.$message.success('已取消收藏');
            }).catch(() => {
                this.$message.info('已取消');
            });
        },
        // 跳转到歌单页面
        goToPlaylist(id) {
            this.$router.push(`/songlist/${id}`);
        }
    }
}
</script>

<style lang="less" scoped>
.favorite-container {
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

.playlist-count {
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

.remove-btn {
    background-color: #fef0f0;
    color: #f56c6c;
    
    &:hover {
        background-color: #f56c6c;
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