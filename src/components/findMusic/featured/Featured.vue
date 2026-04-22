<template>
    <div class="featured-container">
        <h1 class="page-title">精选音乐</h1>
        
        <!-- 精选歌单列表 -->
        <div class="section">
            <h2 class="section-title">精选歌单</h2>
            <el-row :gutter="20">
                <el-col :span="4" v-for="(playlist, index) in featuredPlaylists" :key="index">
                    <div class="playlist-card">
                        <el-image :src="playlist.cover" class="playlist-cover" :preview-src-list="[playlist.cover]"></el-image>
                        <p class="playlist-name">{{ playlist.name }}</p>
                        <p class="playlist-playcount">播放量: {{ playlist.playCount }}</p>
                    </div>
                </el-col>
            </el-row>
        </div>
        
        <!-- 新歌首发 -->
        <div class="section">
            <h2 class="section-title">新歌首发</h2>
            <el-row :gutter="20">
                <el-col :span="8" v-for="(song, index) in newSongs" :key="index">
                    <div class="song-card">
                        <el-image :src="song.cover" class="song-cover" :preview-src-list="[song.cover]"></el-image>
                        <div class="song-info">
                            <p class="song-name">{{ song.name }}</p>
                            <p class="song-artist">{{ song.artist }}</p>
                        </div>
                    </div>
                </el-col>
            </el-row>
        </div>
        
        <!-- 推荐MV -->
        <div class="section">
            <h2 class="section-title">推荐MV</h2>
            <el-row :gutter="20">
                <el-col :span="6" v-for="(mv, index) in recommendedMvs" :key="index">
                    <div class="mv-card">
                        <el-image :src="mv.cover" class="mv-cover" :preview-src-list="[mv.cover]"></el-image>
                        <div class="mv-info">
                            <p class="mv-name">{{ mv.name }}</p>
                            <p class="mv-artist">{{ mv.artist }}</p>
                        </div>
                    </div>
                </el-col>
            </el-row>
        </div>
    </div>
</template>

<script>
export default {
    name: 'Featured',
    data() {
        return {
            // 精选歌单固定数据
            featuredPlaylists: [
                {
                    name: '华语流行精选',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '1234万'
                },
                {
                    name: '欧美热单TOP50',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '890万'
                },
                {
                    name: '治愈系轻音乐',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '456万'
                },
                {
                    name: '经典老歌回忆',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '678万'
                },
                {
                    name: '摇滚精神不朽',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '345万'
                },
                {
                    name: '深夜电台精选',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg',
                    playCount: '234万'
                }
            ],
            // 新歌首发固定数据
            newSongs: [
                {
                    name: '夜曲',
                    artist: '周杰伦',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '晴天',
                    artist: '周杰伦',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '七里香',
                    artist: '周杰伦',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '稻香',
                    artist: '周杰伦',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '青花瓷',
                    artist: '周杰伦',
                    cover: 'https://p5.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '告白气球',
                    artist: '周杰伦',
                    cover: 'https://p6.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                }
            ],
            // 推荐MV固定数据
            recommendedMvs: [
                {
                    name: '不能说的秘密',
                    artist: '周杰伦',
                    cover: 'https://p1.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '烟花易冷',
                    artist: '周杰伦',
                    cover: 'https://p2.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '红尘客栈',
                    artist: '周杰伦',
                    cover: 'https://p3.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                },
                {
                    name: '明明就',
                    artist: '周杰伦',
                    cover: 'https://p4.music.126.net/6y-UleORITEDbvrOLV0Q8A==/5639395138885805.jpg'
                }
            ]
        }
    }
}
</script>

<style lang="less" scoped>
.featured-container {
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

.playlist-playcount {
    font-size: 12px;
    color: #999;
}

.song-card {
    display: flex;
    align-items: center;
    padding: 10px;
    background-color: #f9f9f9;
    border-radius: 8px;
    cursor: pointer;
    transition: background-color 0.3s ease;
    
    &:hover {
        background-color: #f0f0f0;
    }
}

.song-cover {
    width: 60px;
    height: 60px;
    border-radius: 6px;
    margin-right: 15px;
}

.song-info {
    flex: 1;
}

.song-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 5px;
}

.song-artist {
    font-size: 12px;
    color: #999;
}

.mv-card {
    cursor: pointer;
    transition: transform 0.3s ease;
    
    &:hover {
        transform: translateY(-5px);
    }
}

.mv-cover {
    width: 100%;
    height: 120px;
    border-radius: 8px;
    margin-bottom: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
}

.mv-name {
    font-size: 14px;
    font-weight: 500;
    color: #333;
    margin-bottom: 5px;
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
}

.mv-artist {
    font-size: 12px;
    color: #999;
}
</style>