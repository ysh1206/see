<template>
	<div class="register-wrapper" :data-theme="theme">
		<div class="shading">
			<image :src="mobileLoginLogo"/>
		</div>
		<div class="whiteBg">
			<div class="list">
				<form @submit.prevent="submit">
					<div class="item">
						<div class="acea-row row-middle">
							<image :src="urlDomain+'crmebimage/perset/staticImg/phone_1.png'" style="width: 24rpx; height: 34rpx;"></image>
							<input type="number" class="texts" placeholder="请输入手机号码" v-model="account" maxlength="11" required/>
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
					<div class="item">
						<div class="acea-row row-middle">
							<image :src="urlDomain+'crmebimage/perset/staticImg/code_2.png'" style="width: 28rpx; height: 32rpx;"></image>
							<input :type="showConfirmPassword ? 'text' : 'password'" class="texts" placeholder="请确认密码" maxlength="18" v-model="confirmPassword" required style="outline: none !important;" />
							<span class="toggle-pwd" @click="showConfirmPassword = !showConfirmPassword">
								{{ showConfirmPassword ? '隐藏' : '显示' }}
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
			<div class="logon bg_color" @click="submit">注册</div>
			<div class="login-link" @click="goToLogin">
				<text>已有账号？</text>
				<text class="login-text">立即登录</text>
			</div>
		</div>
		<div class="bottom"></div>
	</div>
</template>

<script>
	import dayjs from "@/plugin/dayjs/dayjs.min.js";
	import {
		registerWithoutCaptcha,
		getUserInfo
	} from "@/api/user";
	let app = getApp();
	import {Debounce} from '@/utils/validate.js'
	const BACK_URL = "login_back_url";

	export default {
		name: "Register",
		data: function() {
			return {
				isAgree: false,
				urlDomain: this.$Cache.get("imgHost"),
				account: "",
				password: "",
				confirmPassword: "",
				phone: "",
				theme:app.globalData.theme,
				mobileLoginLogo: '', // 注册页logo
				showPassword: false,
				showConfirmPassword: false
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
			//注册
			submit:Debounce(function() {
				let that = this;
				if (!/^[\w\d]{5,16}$/i.test(that.account)) return that.$util.Tips({
					title: '账号格式不正确，请输入5-16位字母或数字'
				});
				if (!that.password) return that.$util.Tips({
					title: '请填写密码'
				});
				if (!/^(?![0-9]+$)(?![a-zA-Z]+$)[0-9A-Za-z]{6,16}$/i.test(that.password)) return that.$util.Tips({
					title: '密码格式不正确，请输入6-16位字母和数字组合'
				});
				if (!that.confirmPassword) return that.$util.Tips({
					title: '请确认密码'
				});
				if (that.password !== that.confirmPassword) return that.$util.Tips({
					title: '两次输入的密码不一致'
				});
				if (!that.account) return that.$util.Tips({
					title: '请填写手机号码'
				});
				if (!/^1(3|4|5|7|8|9|6)\d{9}$/i.test(that.account)) return that.$util.Tips({
					title: '请输入正确的手机号码'
				});
				if (!that.isAgree) return that.$util.Tips({
					title: '请勾选用户隐私协议'
				});
				uni.showLoading({
					title: '注册中'
				})
				registerWithoutCaptcha({
						account: that.account,
						password: that.password,
						spread_spid: that.$Cache.get("spread")
					}).then(res => {
						that.$util.Tips({
							title: res
						});
						uni.hideLoading();
						// 注册成功后跳转到登录页
						setTimeout(() => {
							uni.navigateBack();
						}, 1500);
					})
					.catch(res => {
						uni.hideLoading();
						that.$util.Tips({
							title: res
						});
					});
			}),
			goToLogin() {
				uni.navigateBack();
			}
		}
	};
</script>

<style lang="scss" scoped>
	page {
		background: #fff;
	}
	
	.main_color{
		@include main_color(theme);
	}
	.bg_color{
		@include main_bg_color(theme);
	}
	
	.acea-row.row-middle {
		input {
			margin-left: 20rpx;
			display: block;
		}
	}
	
	.register-wrapper {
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
	.login-link {
		margin-top: 30rpx;
		text-align: center;
		color: #999;
		.login-text {
			@include main_color(theme);
		}
	}
	.toggle-pwd {
		margin-left: 10rpx;
		cursor: pointer;
		font-size: 28rpx;
		color: #bbb;
		display: flex;
		align-items: center;
	}
	.icon-eye-open:before {
		content: '\e8f4'; /* 你可以替换为实际iconfont编码 */
	}
	.icon-eye-close:before {
		content: '\e8f5'; /* 你可以替换为实际iconfont编码 */
	}
	input[type="password"], input[type="text"], input[type="number"] {
		border: none;
		outline: none;
		background: transparent;
		box-shadow: none;
	}
	input:focus {
		outline: none !important;
		box-shadow: none !important;
	}
</style> 