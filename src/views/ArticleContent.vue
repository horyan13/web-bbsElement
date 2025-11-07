<template>
  <!--文章详情-->
  <div class="posts">
    <el-card shadow="always">
      <div class="detail-container">
        <h2 class="title">标题:{{ articleText.title }}</h2>
        <div class="article-head">
          <div>
            <img class="article-img-head" :src="articleText.userAvatar">&nbsp;&nbsp
          </div>

          <div>
            <p class="article-name">
              {{ articleText.userName }}
            </p>
            <span class="article-time">{{ articleText.postTime }}</span>
            <el-icon style="color: #8A919F;margin-left: 8px;top:2px;margin-right:4px">
              <View/>
            </el-icon>
            <span style="color: #8A919F;font-size: 15px">
              {{ articleText.readCount }}
            </span>

            <el-button link @click="changeFlgGood">
              <el-icon size="16" style="margin-left: 8px;margin-right:4px;top:-2px">
                <Star v-if="flgGood"/>
                <StarFilled v-if="!flgGood"/>
              </el-icon>
            </el-button>
            <span style="color: #8A919F;font-size: 15px">
              {{ articleText.goodCount }}
            </span>
          </div>

        </div>
        <div class="detail" v-html="articleText.content">
        </div>
      </div>
      <!--文章详情--->
    </el-card>


    <el-card style="width: 100%;margin-top: 20px" shadow="always">
      <h2 style="margin-left: 18px;margin-top: 8px;margin-bottom: 10px">评论</h2>
      <el-row style="margin-left: 18px;">
        <el-col :span="2" style="margin-right: -12px;padding-right: 0px;">
          <span>
            <img v-if="!imgFlag" class="img-head1" :src="imgUrl">
            <el-avatar v-if="imgFlag" :size="60" :icon="UserFilled"/>
          </span>
        </el-col>

        <el-col :span="21" style="margin-left: -10px;margin-top: 3px">
          <el-input
              v-model="textarea"
              style="width: 100%;"
              maxlength="816"
              :autosize="{ minRows: 5, maxRows: 6 }"
              show-word-limit
              type="textarea"
              placeholder="友善交流"
          >
          </el-input>

        </el-col>
        <el-col :span="1" style="margin-left: 4px;margin-top:85px">
          <el-button type="primary" :disabled="!textarea" @click="addRemark(textarea)">发送</el-button>
        </el-col>
      </el-row>

      <el-row style="margin-left: 18px;margin-top: 20px;margin-bottom: 25px;">
        <el-col :span="1" style="margin-right: -10px;">
          <el-link style="font-size: 16px">最热</el-link>
        </el-col>
        <div style="color: #8c939d;opacity: 0.8">|</div>
        <el-col :span="1" style="margin-left: 10px;">
          <el-link style="font-size: 16px">最新</el-link>
        </el-col>
      </el-row>


      <!--评论1-->
      <el-row style="margin-left: 18px;margin-top: 18px" v-for="(data) in remarks" :key="data.cid">

        <el-col :span="2" style="margin-right: -12px;">
          <span>
            <img v-if="!imgFlag" class="img-head" :src="data.upath" :key="data.uid">
           
          </span>
        </el-col>
        <el-col :span="21" style="margin-left: -30px;">
          <div style="color: #6b778c">{{ data.username }}</div>
          <div>{{ data.context }}</div>
          <span style="color: #6b778c">{{ data.createTime }}</span>
          <span style="margin-left: 15px;margin-right: 5px;">
            <el-link>
              <el-icon style="transform: rotate(90deg);margin-right: 5px;">
                <Pointer/>
              </el-icon>点赞
           </el-link>
          </span>
          <span style="margin-left: 10px;" @click="data.changeInput ? data.changeInput = false : data.changeInput =true">
            <el-link> 
              <el-icon style="margin-right: 5px;">
                <ChatDotSquare/>
              </el-icon>评论 
            </el-link>
          </span>
          <div>
            <el-input
                v-model="data.textarea"
                style="width: 100%;"
                maxlength="816"
                :autosize="{ minRows: 4, maxRows: 6 }"
                show-word-limit
                type="textarea"
                placeholder="友善交流"
                v-if="data.changeInput"
            />
          </div>
        </el-col>
        <el-col :span="1" style="margin-left: 4px;margin-top:120px" v-if="data.changeInput">
          <el-button type="primary" :disabled="!data.textarea" @click="addRemarkSon(data.cid,data.textarea,data.uid)">发送</el-button>
        </el-col>
        
        
        <!--子评论-->
        <div style="width: 100%;" v-for="son in data.sonRemarks" :key="son.pid">
          <el-row style="margin-left: 80px;margin-top: 10px;">
            <el-col :span="2" style="margin-right: -2px;">
              <span>
                <img v-if="!imgFlag" class="img-head" :src="son.ppath">
              </span>
            </el-col>
            <el-col :span="21" style="margin-left: -30px;">
              <div style="margin-bottom: 8px;">
                <span :key="son.suid" style="color: #6b778c">{{ son.uname }}</span> 
                <span> 回复 </span> 
                <span :key="son.rid" style="color: #6b778c;margin-right: 4px">{{ son.rname }}</span>
                <span style="color: #6b778c;margin-right: 4px">:</span>
                <span>{{ son.pcontext }}!</span>
              </div>
              <div>
                <span style="color: #6b778c">{{ son.screateTime }}</span>
                <span style="margin-left: 25px;margin-right: 5px;">
                <el-link>
                  <el-icon style="transform: rotate(90deg)">
                    <Pointer/>
                  </el-icon>点赞
               </el-link>
              </span>
                <span style="margin-left: 10px;" @click="son.changeInputSon ? son.changeInputSon=false : son.changeInputSon=true">
                <el-link> 
                  <el-icon style="margin-right: 5px;">
                    <ChatDotSquare/>
                  </el-icon>评论 
                </el-link>
              </span>
              </div>
              
              <div>
                <el-input
                    v-model="son.textarea"
                    style="width: 100%;"
                    maxlength="816"
                    :autosize="{ minRows: 4, maxRows: 6 }"
                    show-word-limit
                    type="textarea"
                    placeholder="友善交流"
                    v-if="son.changeInputSon"
                />
              </div>
            </el-col>
            <el-col :span="1" style="margin-left: 4px;margin-top:120px" v-if="son.changeInputSon">
              <el-button type="primary" :disabled="!son.textarea" @click="addRemarkSon(data.cid,son.textarea,son.rid)">发送</el-button>
            </el-col>

          </el-row>

        </div>


      </el-row>
      <!--子评论区-->


    </el-card>
  </div>
</template>

<script lang="ts" setup>
import hljs from "highlight.js";
import 'highlight.js/styles/atom-one-dark.css' //样式
import {nextTick, onMounted, reactive, ref} from "vue";
import {ElMessage} from 'element-plus';
import instance from "../axios/myAxios.js";
import {useRoute, useRouter} from "vue-router";
import {Star, UserFilled, Pointer, ChatDotSquare} from "@element-plus/icons-vue";
const router = useRouter();
const route = useRoute();
/** 文章详情 **/

// //代码高亮
onMounted(() => {
  articleData();
  articleDataRead();
  remarkData();
  GetUserinfo();
},)

/** 点赞触发事件 start **/
const flgGood = ref(true)
/** 点赞触发事件 end **/

/** 评论区 切换**/
const imgFlag = ref(false);
const textarea = ref(null)
const changeFlgGood = () => {
  if (flgGood.value == true) {
    flgGood.value = false;
  } else {
    flgGood.value = true;
  }
}

/** 二级评论区 **/
const flagText = ref(false);
function changeFlagText (value) {
  console.log(value)
  return !value;
}

function highlightCode() {
  nextTick(() => {
    let blocks = document.querySelectorAll("pre code")
    blocks.forEach(item => {
      hljs.highlightBlock(item);
    })
  })
}

/**文章详情**/

let articleText = reactive(
    {
      title: '',
      userName: '',
      postTime: null,
      readCount: null,
      content: '',
      userAvatar: '',
      goodCount: '',
    }
)

const articleDataRead = async () => {
  await instance.request({
    url: '/article/readCount',
    method: 'get',
    params: {
      articleId: route.query.id
    }
  }).then(res => {
    if (res.code == 200) {
      
      
    }
  }).catch(error => {
    ElMessage.error('数据错误')
  })
}

const articleData = async () => {
  await instance.request({
    url: '/article',
    method: 'get',
    params: {
      articleId: route.query.id
    }
  }).then(res => {
    if (res.code == 200) {
      articleText.title = res.data.title;
      articleText.userName = res.data.userName;
      let time = new Date(res.data.postTime).toJSON();
      articleText.postTime = new Date(+new Date(time) + 8 * 3600 * 1000).toISOString().replace(/T/g, ' ').replace(/\.[\d]{3}Z/, '')
      articleText.readCount = res.data.readCount;
      articleText.content = res.data.content;
      articleText.userAvatar = res.data.user.userAvatar;
      articleText.goodCount = res.data.goodCount;
      highlightCode();
    }
  }).catch(error => {
    ElMessage.error('数据错误')
  })
}

/** 查询的评论区的评论 **/
const remarks = ref([]);
const sonRemarks = ref([])
/****  查找 评论区 ****/

const remarkData = async () => {
  await instance.request({
    url: 'remark/gain',
    method: 'get',
    params: {
      aid: route.query.id
    }
  }).then(res => {
    if (res.code == 200) {
      for (const p of res.data) {
        const date = new Date();
        const date2 = new Date(p.createTime);
        const a = date - date2;
        const seconds = Math.round(a / 1000); //秒
        const minutes = Math.round(a / (1000 * 60)); // 分钟
        const hours = Math.round(a / (1000 * 60 * 60)); // 小时
        const days = Math.round(a / (1000 * 60 * 60 * 24)); //天数
        
        if (days > 0) {
          p.createTime = days + "天前"
        } else if (hours > 0) {
          p.createTime = hours + "小时前"
        } else if (minutes > 0) {
          p.createTime = minutes + "分钟前"
        } else {
          if (seconds < 0) {
            p.createTime = "1秒前";
          } else {
            p.createTime = seconds + "秒前"
          }
        }
        const i = 0;
        for(const son of p.sonRemarks){
          const date3 = new Date();
          const date4 = new Date(son.screateTime);
          const b = date3 - date4;
          const seconds2 = Math.round(b / 1000); //秒
          const minutes2 = Math.round(b / (1000 * 60)); // 分钟
          const hours2 = Math.round(b / (1000 * 60 * 60)); // 小时
          const days2 = Math.round(b / (1000 * 60 * 60 * 24)); //天数
          if (days2 > 0) {
            son.screateTime = days2 + "天前"
          } else if (hours2 > 0) {
            son.screateTime = hours2 + "小时前"
          } else if (minutes2 > 0) {
            son.screateTime = minutes2 + "分钟前"
          } else {
            if (seconds2 < 0) {
              son.screateTime = "1秒前";
            } else {
              son.screateTime = seconds2 + "秒前"
            }
          }
          p.sonRemarks[i].screateTime = son.screateTime;
          p.sonRemarks[i].changeInputSon = false;
          p.sonRemarks[i].textarea = null;
          p.changeInput = false;
          p.textarea = null;
        }
        remarks.value.push(p)
        console.log(remarks.value);
      }

    }
  }).catch(error => {
    ElMessage.error("数据错误")
  })
}

const imgUrl = ref('');

// 查找用户id
async function GetUserinfo() {
  await instance.get('/user/info').then(res => {
    if (res.code == 200) {
      if (res.data != null) {
        imgUrl.value = res.data.userAvatar;
      }
    }
  }).catch(error => {

  })
}

//添加父评论
const addRemark = ref(async (value) => {
  await instance.request({
    url: '/remark/new',
    method: 'post',
    params: {
      aid: route.query.id,
      context: value
    }
  }).then(res => {
    if (res.code != 200) {
      ElMessage.error("评论错误")
    }
    if (res.code == 200) {
      location.reload();
      ElMessage.success("评论成功");
    }

  }).catch(error => {
    ElMessage.error('评论失败')
  })
})

//添加子评论
const addRemarkSon = ref(async (...value) =>{
  await instance.request({
    url: '/remark/newSon',
    method: 'post',
    params: {
      cid:value[0],
      rid:value[2],
      context:value[1],
    }
  }).then(res => {
    if (res.code != 200) {
      ElMessage.error("评论错误")
    }
    if (res.code == 200) {
      location.reload();
      ElMessage.success("评论成功");
    }

  }).catch(error => {
    ElMessage.error('评论失败')
  })
})




</script>

<style scoped>
/** 文章样式 ***/
.detail-container {
  padding-left: 0px;
  padding-right: 0px;
}

.title {
  font-size: 16px;
  font-weight: bolder;
}

.article-head {
  display: -webkit-flex;
  display: flex;
  border-bottom: 1px solid darkgray;
}

.article-name {
  font-size: 16px;

  margin-left: 10px;
  margin-top: 0px;
  margin-bottom: 4px;
  padding-bottom: 0px;
  padding-top: 10px;
}

.article-img-head {
  width: 77px;
  height: 77px;
  padding-bottom: 4px;
  border-radius: 50%;
}

.article-time {
  color: #8A919F;
  font-size: 15px;
}

/**文章样式**/

/*卡片的样式*/


.posts {
  top: 50px;
  position: absolute;
  margin-top: 5px;
  margin-left: 15%;
  width: 70%;
}

.img-head1 {
  width: 60px;
  height: 60px;
  border-radius: 50%;
}

.img-head {
  width: 52px;
  height: 52px;
  border-radius: 50%;
}
</style>