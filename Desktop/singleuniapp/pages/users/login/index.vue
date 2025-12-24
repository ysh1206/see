<template>
	<div class="login-wrapper" :data-theme="theme">
		<div class="shading">
			<image :src="mobileLoginLogo"/>
		</div>
		<div class="whiteBg">
			<div class="list">
				<form @submit.prevent="submit">
					<div class="item">
						<div class="acea-row row-middle">
							<image :src="urlDomain+'crmebimage/perset/staticImg/phone_1.png'"  style="width: 24rpx; height: 34rpx;"></image>
							<input type="text" class="texts" placeholder="请输入手机号" v-model="account" maxlength="32" required/>
						</div>
					</div>
					<div class="item">
						<div class="acea-row row-middle">
							<image :src="urlDomain+'crmebimage/perset/staticImg/code_2.png'" style="width: 28rpx; height: 32rpx;"></image>
							<input :type="showPassword ? 'text' : 'password'" class="texts" placeholder="请输入密码" maxlength="18" v-model="password" required style="outline: none !important;"/>
							<span class="toggle-pwd" @click="showPassword = !showPassword">
								{{ showPassword ? '隐藏' : '显示' }}
							</span>
						</div>
					</div>
				</form>
			</div>
			<view class="protocol acea-row row-between-wrapper">
				<checkbox-group class="checkgroup acea-row" @change='isAgree=!isAgree'  style="align-items: end;">
					<checkbox class="checkbox" :checked="isAgree ? true : false" />
					<text class="protocol_text">我已阅读并同意
						<text @click="userAgree"
							class="font_pro">《隐私政策》
						</text>
					</text>
				</checkbox-group>
			</view>
			<div class="logon bg_color" @click="submit">登录</div>
			<div class="register-link" @click="goToRegister">
				<text>还没有账号？</text>
				<text class="register-text">立即注册</text>
			</div>
		</div>
		<div class="bottom"></div>
	</div>
</template>
<script>
	import dayjs from "@/plugin/dayjs/dayjs.min.js";
	import { loginH5, getUserInfo } from "@/api/user";
	let app = getApp();
	const BACK_URL = "login_back_url";

	export default {
		name: "Login",
		data: function() {
			return {
				isAgree: false,
				urlDomain: this.$Cache.get("imgHost"),
				account: "",
				password: "",
				theme: app.globalData.theme,
				mobileLoginLogo: '', // 登录页logo
				showPassword: false,
			};
		},
		mounted: function() {
			this.getBusee()
		},
		onShow() {
			this.getBusee()
		},
		methods: {
			getBusee(){
				const value = uni.getStorageSync('urlKey');
				if (value) {
					this.mobileLoginLogo = value
				}
			},
			userAgree(type) {
				uni.navigateTo({
					url: '/pages/users/app_privacy/index'
				})
			},
			//账号密码登录
			submit: function() {
				let that = this;
				if (!that.account) return that.$util.Tips({
					title: '请输入账号或手机号'
				});
				if (!that.password) return that.$util.Tips({
					title: '请填写密码'
				});
				if (!that.isAgree) return that.$util.Tips({
					title: '请勾选用户隐私协议'
				});
				uni.showLoading({
					title: '登录中'
				})
				loginH5({
					account: that.account,
					password: that.password,
					spread_spid: that.$Cache.get("spread")
				}).then(({data}) => {
					this.$store.commit("LOGIN", {
						'token': data.token
					});
					uni.hideLoading();
					that.getUserInfo(data);
				})
				.catch(e => {
					uni.hideLoading();
					that.$util.Tips({
						title: e
					});
				});
			},
			getUserInfo(data){
				this.$store.commit("SETUID", data.uid); 
				getUserInfo().then(res => {
					this.$store.commit("UPDATE_USERINFO", res.data);
					let backUrl = this.$Cache.get(BACK_URL) || "/pages/index/index";
					if (backUrl.indexOf('/pages/users/login/index') !== -1) { 
						backUrl = '/pages/index/index';
					}
					uni.reLaunch({
						url: backUrl
					});
				})
			},
			goToRegister() {
				uni.navigateTo({
					url: '/pages/users/register/index'
				});
			}
		}
	};
</script>
<style lang="scss" scoped>
	page {
		background: #fff;
	}
	.register-link {
		margin-top: 30rpx;
		text-align: center;
		color: #999;
		.register-text {
			@include main_color(theme);
		}
	}
	.main_color{
		@include main_color(theme);
	}
	.bg_color{
		@include main_bg_color(theme);
	}
	.code img {
		width: 100%;
		height: 100%;
	}
	
	.acea-row.row-middle {
		input {
			margin-left: 20rpx;
			display: block;
		}
	}
	
	.login-wrapper {
		padding: 30rpx;
	
		.shading {
			display: flex;
			align-items: center;
			justify-content: center;
			width: 100%;
	
			/* #ifdef APP-VUE */
			margin-top: 50rpx;
			/* #endif */
			/* #ifndef APP-VUE */
	
			margin-top: 200rpx;
			/* #endif */
	
	
			image {
				width: 180rpx;
				height: 180rpx;
			}
		}
	
		.whiteBg {
			margin-top: 100rpx;
	
			.list {
				border-radius: 16rpx;
				overflow: hidden;
	
				.item {
					border-bottom: 1px solid #F0F0F0;
					background: #fff;
	
					.row-middle {
						position: relative;
						padding: 16rpx 45rpx;
						
						.texts{
							flex: 1;
							font-size: 28rpx;
							height: 80rpx;
							line-height: 80rpx;
							display: flex;
							justify-content: center;
							align-items: center;
							border: none;
						}
	
						input {
							flex: 1;
							font-size: 28rpx;
							height: 80rpx;
							line-height: 80rpx;
							display: flex;
							justify-content: center;
							align-items: center;
							
						}
	
						.code {
							position: absolute;
							right: 30rpx;
							top: 50%;
							color: $theme-color;
							font-size: 26rpx;
							transform: translateY(-50%);
						}
					}
				}
			}
	
			.logon {
				display: flex;
				align-items: center;
				justify-content: center;
				width: 100%;
				height: 86rpx;
				margin-top: 80rpx;
				background-color: $theme-color;
				border-radius: 120rpx;
				color: #FFFFFF;
				font-size: 30rpx;
			}
	
			.tips {
				margin: 30rpx;
				text-align: center;
				color: #999;
			}
		}
	}
	.protocol {
		margin: 30rpx 0;
		padding-left: 44rpx;
		.protocol_text {
			.font_pro {
				@include main_color(theme);
			}
		}
	}
</style>
